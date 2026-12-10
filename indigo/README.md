# Indigo Protocol

[Indigo](https://indigoprotocol.io/) is a decentralised synthetic-asset protocol on Cardano. Users lock ADA as collateral inside a Collateralised Debt Position (CDP) and mint *iAssets* — on-chain synthetic representations of real-world assets such as the US dollar (iUSD), Bitcoin (iBTC), Ether (iETH), and Solana (iSOL). The synthetic side is backed by over-collateralised ADA reserves and tracks underlying prices via on-chain oracles.

Indigo also runs two adjacent products in the same contract suite: a **Stability Pool**, where iAsset holders deposit synthetics to absorb under-collateralised CDPs in exchange for a share of liquidated collateral, and **INDY staking**, where holders of the governance token stake to vote on protocol parameters and earn protocol revenue. End users typically interact through the Indigo web app to open positions, borrow against ADA collateral, and earn yield on idle iAssets.

This tx3 covers the user-facing surface: CDP adjust (deposit / repay), borrow, withdraw, and close, Stability Pool create / adjust / close (request side), and INDY staking. Opening a brand-new CDP (`create_cdp`) is not implementable in V3 (see *Important considerations*), and the Stability Pool request transactions are currently blocked by a tx3 integer limit. Batcher-side processing of SP requests is out of scope.

## Overview

Indigo is a script-heavy protocol — every transaction reads one or more reference inputs (price / interest oracles, iAsset config and state) and spends at least one validator UTxO. Architecturally:

- **CDPs** are individual script UTxOs holding collateral, with the synthetic debt encoded in the datum. Every adjust settles accrued interest, computed from the iAsset's interest oracle; borrowing and collateral withdrawal also run a Pyth price check.
- **Stability Pool** uses a two-step pattern: the user submits a *request* UTxO to the pool, and a batcher later processes the request against the pool state. This tx3 implements the request side only.
- **INDY staking** uses structured datums on a manager + position pair; adjusting or unstaking co-spends the staking manager (and unstake burns the position NFT).

This implementation was built from on-chain analysis and verified against real mainnet transactions; the deployed contracts differ in several ways from the public GitHub source.

## Transactions

| Transaction | Description |
|---|---|
| `adjust_cdp_mint` | Deposit ADA collateral into a CDP, settling accrued interest |
| `adjust_cdp_burn` | Burn iAssets to repay CDP debt, settling accrued interest |
| `close_cdp` | Burn all iAsset debt and the CDP NFT, reclaiming collateral |
| `withdraw_cdp` | Remove ADA collateral from a CDP (runs the Pyth price check) |
| `borrow_cdp` | Mint more iAsset debt against a CDP (Pyth price check + treasury fee) |
| `create_sp_account` | *[BLOCKED — tx3 u64 integer ceiling]* Request opening a Stability Pool account |
| `adjust_sp_account` | *[BLOCKED — tx3 u64 integer ceiling]* Request a Stability Pool deposit / withdrawal |
| `close_sp_account` | *[BLOCKED — tx3 u64 integer ceiling]* Request closing a Stability Pool account |
| `create_staking` | Stake INDY governance tokens, minting a position NFT |
| `adjust_staking` | Add INDY to an existing staking position, paying out its pending ADA reward |
| `withdraw_staking` | Withdraw part of the INDY from an existing staking position, paying out its pending ADA reward |
| `unstake` | Close a staking position, withdrawing INDY plus its pending ADA reward |

> Opening a new CDP (`create_cdp`) is **not implemented** in V3: its 11-field creator redeemer
> couples to the transaction's input ordering, which tx3 cannot guarantee (see *Important considerations*).

## Important considerations

- **On-chain version mismatch.** The deployed contracts differ from the public GitHub source in several ways (extra datum fields, different redeemer structures). This tx3 was built from on-chain analysis and verified against real transactions.
- **CDP validator version.** On-chain CDPs use V3: `AdjustCDP` has 4 fields (the 4th is a price-oracle pointer), and the CDP datum gained a collateral `AssetClass` (5 inner fields). Staking validators use V3 structured datums. Re-pointed from the dead VX deployment (see `investigation/v3-findings.md`).
- **Plutus language.** All V3 validators (CDP spend, interest collection, treasury, stability pool, staking, Pyth state-withdraw) are **PlutusV3**; the minting policies (iAsset, CDP NFT, staking) remain **PlutusV2** and INDY is a native timelock script (verified on-chain).
- **ADA-collateral CDPs only.** The CDP transactions write ADA as the CDP's collateral asset, so they work on ADA-collateral CDPs only. A CDP backed by another collateral asset (NIGHT, USDCx, …) is rejected by the validator.
- **Deposit and repay need no price check.** `adjust_cdp_mint` only deposits collateral and `adjust_cdp_burn` only repays debt. Borrowing (`borrow_cdp`) and withdrawing collateral (`withdraw_cdp`) need the Pyth price check.
- **Wallet ADA for staking changes.** `adjust_staking` and `withdraw_staking` take the fees and the change output's min-UTxO from the user's own ADA, in a UTxO other than the 5 ADA collateral. The pending reward does not count toward it, so a staker needs about 3 ADA besides the collateral even when the reward would cover the change.
- **Vote-locked staking positions.** `adjust_staking` and `withdraw_staking` cannot rewrite a position whose vote-lock list is populated, because tx3 cannot yet encode that list. It supports positions without vote-locks only.
- **Double-wrapped datums.** CDP datums are double-wrapped (`Constr(0, [Constr(0, [fields...])])`), which the type definitions reflect.
- **Network profile required.** Policy IDs, reference script UTxOs, and script addresses must be configured per network in the trix profile.
- **Reference scripts.** Eleven reference-script UTxOs are configured in the env: CDP spend, CDP creator, collector, iAsset mint, CDP NFT mint, stability pool, staking, staking-position mint, interest collection (V3), Pyth state-withdraw (V3), and treasury (V3). The price-checked CDP ops (`withdraw_cdp` / `borrow_cdp`) additionally take the Pyth feed validator ref for the CDP's iAsset/collateral pair.
- **Stability Pool request/process pattern.** SP operations are two-step — user submits a request UTxO; a batcher processes it. This tx3 implements only the request side.
- **Caller-provided oracle values.** Although `datum_is` lets tx3 read fields from reference inputs, `timestamp_ms` and the interest accumulator are independent of the oracle datum and must be supplied by the caller.

## Caller preparation

Several parameters must be queried from on-chain UTxOs/datums or computed off-chain before invoking a transaction. The authoritative per-parameter reference is the `///` doc on each parameter in `main.tx3` (surfaced in the TII); the notable caller-supplied values are summarised below (obvious identity inputs like `owner_pkh` / `iasset_name` are omitted).

### Common to the CDP write ops

| Parameter | Source |
|---|---|
| `cdp_utxo: UtxoRef` | The CDP being spent (queried on-chain). |
| `collector_utxo: UtxoRef` | An Interest Collection UTxO, co-spent to settle accrued interest (queried). Use one of the plain collector UTxOs, not the one holding the `INTEREST_ADMIN` token, which the collector refuses to spend. |
| `timestamp_ms: Int` | Current POSIX time in milliseconds (validator time check). |
| `accumulator: Int` | Current interest accumulator, computed off-chain from the interest oracle. |
| `interest_fee: Int` | Accrued interest (iAsset) paid to the Interest Collector; computed off-chain. |
| `new_minted_total`, `new_collateral: Int` | Resulting CDP datum values. The new debt is old debt + the debt change + `interest_fee`. |
| `iasset_config_utxo`, `collateral_asset_utxo`, `interest_oracle_utxo: UtxoRef` | Read-only reference inputs carrying the iAsset config / collateral-asset / interest-oracle datums (queried). |

### `adjust_cdp_mint` / `adjust_cdp_burn`

| Parameter | Source |
|---|---|
| `minted_change`, `collateral_change: Int` | Deltas for the adjust redeemer. Deposit: `minted_change = 0`, `collateral_change` > 0. Repay: `minted_change` < 0 (minus the iAsset repaid), `collateral_change = 0`. |
| `mint_to_user` (mint) | 0 for a deposit. |
| `burn_amount` (burn) | `-minted_change - interest_fee`: the repay less the interest paid to the collector. |
| `interest_oracle_utxo`, `iasset_state_utxo: UtxoRef` | The iAsset's interest oracle and collateral-asset state reference inputs. |
| `price_oracle_idx: OracleIdx` | `OracleVoid` (no price check), passed as `{"struct": {"constructor": 2, "fields": []}}`. |

### `close_cdp`

| Parameter | Source |
|---|---|
| `burn_amount: Int` | Total iAsset debt to burn (closes the whole position). |
| `collateral_asset_utxo`, `interest_oracle_utxo: UtxoRef` | Reference inputs for the collateral-asset and interest-oracle datums. |

`close_cdp` is a plain close — it neither touches the Stability Pool nor runs a Pyth price check.

### Pyth price-checked ops — `withdraw_cdp`, `borrow_cdp`

On top of the common CDP inputs:

| Parameter | Source |
|---|---|
| `pyth_message: Bytes` | Pyth price-update message consumed by the Pyth state-update withdrawal. |
| `pyth_timestamp_ms: Int` | POSIX time (ms) of the Pyth price update. The validity window is set to 20 s before through 280 s after it, the price age the Pyth state validator accepts. |
| `feed_price_a`, `feed_price_b: Int` | Price numerator / denominator asserted by the feed withdrawal (derived off-chain from the Pyth message). |
| `feed_val_ref: UtxoRef` | Reference UTxO carrying the Pyth feed validator for the CDP's iAsset/collateral pair. |

The feed validator is per iAsset/collateral pair, not per iAsset: the collateral-asset state datum (`collateral_asset_utxo`) names its script hash. The `FeedValidator` party is that script's reward address. For iUSD against ADA it is `4cb907af…`.

`borrow_cdp` also drives the treasury fee path. Because tx3 cannot decompose a `UtxoRef` into a datum, the CDP and treasury inputs are additionally passed as `txhash` + `idx` to rebuild their continuity `OutRef`s:

| Parameter | Source |
|---|---|
| `debt_adjustment: Int` | iAsset debt to mint (the borrow amount). |
| `treasury_fee: Int` | iAsset debt-minting fee paid to the treasury. |
| `treasury_utxo: UtxoRef` + `treasury_txhash: Bytes` / `treasury_idx: Int` | Treasury UTxO co-spent for the fee (txhash/idx rebuild its OutRef). |
| `cdp_txhash: Bytes` / `cdp_idx: Int` | The CDP input's txhash/idx (rebuilds the CDP continuity OutRef). |

### Stability Pool ops *(blocked — see considerations)* — `create_sp_account`, `adjust_sp_account`, `close_sp_account`

| Parameter | Source |
|---|---|
| `snap_p`, `snap_d`, `snap_epoch`, `snap_scale: Int` | The 4-field pool snapshot from the on-chain SP pool datum. |
| `deposits: List<Tuple<AssetClass, SPDecimal>>` | The account's deposit entries (adjust / close), from the SP account datum. |
| `created_at: Int` | The account's creation timestamp (adjust / close). |
| `account_lovelace` / `close_lovelace`, `deposit_amount` / `deposit_change: Int` | ADA held in / moved by the account, and the iAsset deposit delta. |
| `out_pkh`, `out_stake: Bytes` | The user's output address as payment + stake key hashes (replaces a single `Address`). |
| `account_utxo: UtxoRef` | The user's SP account UTxO (adjust / close). |

### Staking ops — `create_staking`, `adjust_staking`, `withdraw_staking`, `unstake`

| Parameter | Source |
|---|---|
| `manager_utxo: UtxoRef` | The singleton Staking Manager UTxO, co-spent to update the total stake (queried). |
| `position_utxo: UtxoRef` | The user's staking position UTxO (adjust / withdraw / unstake). |
| `old_total_stake: Int` | Current Manager total stake, read from the Manager datum. |
| `current_snapshot_ada` / `snapshot_ada: Int` | Reward-snapshot ADA from the Manager datum. |
| `indy_amount` / `adjust_amount` / `withdraw_amount` / `unstake_amount: Int` | INDY staked / added / partly withdrawn / fully withdrawn. Each is positive. |
| `reward_lovelace: Int` | Pending ADA reward (adjust / withdraw / unstake), paid from the Manager to the user: floor of (Manager snapshot − position snapshot) × the position's staked INDY / 10^12. |
| `position_locked: List<Tuple<Int, LockedEntry>>` | The position's vote-lock list (adjust / withdraw). It must be empty, passed as `{"list": []}`. Positions with vote-locks are unsupported. |

INDY and staking-position token identifiers come from the network profile, not caller params.

## References

- **Smart contracts:** the V3 validators (CDP spend, interest collection, treasury, stability pool, staking, Pyth state-withdraw) are **PlutusV3**; the minting policies (iAsset, CDP NFT, staking manager/position) remain **PlutusV2** and INDY is a native (timelock) script — verified on-chain. [IndigoProtocol/indigo-smart-contracts](https://github.com/IndigoProtocol/indigo-smart-contracts)
- **VX upgrade:** [IndigoProtocol/indigo-upgrade-details-v2](https://github.com/IndigoProtocol/indigo-upgrade-details-v2)
- **Homepage / app:** [indigoprotocol.io](https://indigoprotocol.io/)
- **Research notes:** [`investigation/`](./investigation/) — on-chain analysis, datum decoding, and version-mismatch findings.
