# Yieldcoin: Technical Case Study

Engineering a crosschain yield protocol with Chainlink

> Paste the [raw Markdown URL](https://raw.githubusercontent.com/contractlevel/yield-v2/refs/heads/main/docs/case-study.md) to your agent to read or ask questions about this case study.

## Introduction

Yieldcoin is an automated, crosschain yield optimizer that uses Chainlink CRE & CCIP to position an underlying asset across chains and lending protocols. It started as a project for Chainlink's Chromion hackathon on 30 May 2025, [won the grand prize](https://chain.link/blog/announcing-the-chainlink-chromion-hackathon-winners#chainlink-grand-prize-dollar35000), and went live as a production system on 14 October 2026.

The production system moves USDC across 12 Aave & Compound markets on 6 EVM chains, using Chainlink for automation and crosschain coordination. Yield comes from supplying USDC to those lending markets, and borrowers paying interest.

I designed and built Yieldcoin, including the contracts, CRE workflow, relay, frontend, deployment tooling, and security suite. Through [Contract Level](https://contractlevel.com), I offer protocol design, smart contract development, Chainlink integrations, and security engineering.

Yieldcoin currently operates as private financial infrastructure. See the live protocol here: [yield.contractlevel.com](https://yield.contractlevel.com).

The core smart contract logic has been property tested, formally verified, and externally audited. Scope and subsequent changes discussed in Part III.

_Note: Prior Yieldcoin articles discussing technical implementations that differ to this should be considered stale, ie Yieldcoin does NOT currently implement Chainlink ACE or performance fees._

## Contents

For an overview of the architecture and production results, start with Parts I and IV. Parts II and III cover the crosschain state machine and security engineering in detail. Part V covers lessons, future work, and Contract Level services.

1. [Part I: System Design](#part-i-system-design)
   - [Prototype Redesign](#prototype-redesign)
   - [Architecture](#architecture)
   - [Yield Mechanics](#yield-mechanics)
   - [User Experience](#user-experience)

2. [Part II: Crosschain State Machine](#part-ii-crosschain-state-machine)
   - [Rebalance](#rebalance)
   - [Epochs](#epochs)
   - [Accounting & Claims](#accounting--claims)
   - [Recovery](#recovery)
   - [Operational Execution](#operational-execution)

3. [Part III: Security Engineering](#part-iii-security-engineering)
   - [Development Approach](#development-approach)
   - [Execution Paths, Tests & Documentation](#execution-paths-tests--documentation)
   - [Chimera Invariant Suite](#chimera-invariant-suite)
   - [Certora Formal Verification](#certora-formal-verification)
   - [AI Review & Findings](#ai-review--findings)
   - [Development Findings](#development-findings)
   - [CRE & Relay Testing](#cre--relay-testing)
   - [External Audit & Remediation](#external-audit--remediation)
   - [Post-Audit Changes & Verification](#post-audit-changes--verification)
   - [Roles, Timelock & Operational Authority](#roles-timelock--operational-authority)
   - [Remaining Assumptions](#remaining-assumptions)

4. [Part IV: Production Operations](#part-iv-production-operations)
   - [Deployment & Launch](#deployment--launch)
   - [Initial Management-Fee Offset](#initial-management-fee-offset)
   - [APY Observation Timing](#apy-observation-timing)
   - [Event and State Timing](#event-and-state-timing)
   - [Workflow Redeployment](#workflow-redeployment)
   - [Production Returns & Costs](#production-returns--costs)

5. [Part V: Lessons & Reflections](#part-v-lessons--reflections)
   - [Technical Lessons](#technical-lessons)
   - [Commercial Lessons](#commercial-lessons)
   - [Yieldcoin Roadmap](#yieldcoin-roadmap)
   - [Contract Level as a Service](#contract-level-as-a-service)

# Part I: System Design

## Prototype Redesign

The [original V1 prototype](https://github.com/contractlevel/yield) supported concurrent deposits and withdrawals on all integrated chains, and lacked recovery for failed crosschain operations. Recon's Magic AI tool exposed the need for recovery modes, but concurrent operations could still price against inconsistent Total Value Locked (TVL) and share counts across chains.

[V2](https://github.com/contractlevel/yield-v2) (the production codebase) was rebuilt around recovery modes and single-chain epoch batching. Users submit intents on a single (Parent) chain, and accounting is settled together before moving the net assets across chains. This gives up deposits and withdrawals on every chain in exchange for simpler accounting and recovery. The race conditions are discussed in [this earlier article](https://medium.com/@contractlevel/yieldcoin-crosschain-race-conditions-35c69b74297b).

## Architecture

Yieldcoin's production architecture consists of onchain & offchain components. One chain is the "Parent" (Home) chain, with the other integrated chains considered "Childs".

Base is the Parent chain because of its USDC activity and x402 adoption. AI agents receiving USDC payments through x402 could park those funds in Yieldcoin. Neither of these are technical requirements.

Child chains: Ethereum, Arbitrum, Avalanche, Optimism, Polygon.

Integrated protocols: Aave v3, Aave v4, Compound v3. Not every protocol is supported on every chain.

Funds are deployed into one active strategy at a time - a supported protocol on a supported chain. This keeps the system simple; current TVL does not warrant splitting across strategies. Supporting multiple strategies would require further research and a major protocol upgrade.

All chains have the following contracts:

- A vault extending [BaseVault](https://github.com/contractlevel/yield-v2/blob/main/evm/src/vaults/BaseVault.sol)
- [AdapterRegistry](https://github.com/contractlevel/yield-v2/blob/main/evm/src/modules/AdapterRegistry.sol)
- [WorkflowRouter](https://github.com/contractlevel/yield-v2/blob/main/evm/src/modules/WorkflowRouter.sol)

The Parent chain has a [ParentVault](https://github.com/contractlevel/yield-v2/blob/main/evm/src/vaults/ParentVault.sol), and each child chain has a [ChildVault](https://github.com/contractlevel/yield-v2/blob/main/evm/src/vaults/ChildVault.sol). The Parent chain also has the [YieldcoinShare](https://github.com/contractlevel/yield-v2/blob/main/evm/src/token/YieldcoinShare.sol) token.

The ParentVault tracks system-wide state (ie active strategy, accounting). Crosschain transfers happen at the protocol level.

ParentVault, ChildVault, and YieldcoinShare are upgradeable through UUPS proxies, with upgrade authority held by each chain's three-day timelock. WorkflowRouter, AdapterRegistry, and the protocol adapters are not upgradeable. Roles and admin powers are discussed in Part III.

Yieldcoin tokens are minted in exchange for deposits and burned for redemptions/withdrawals. They represent proportional ownership of Yieldcoin's TVL.

All crosschain transactions transfer native USDC between vaults via Chainlink CCIP for rebalances, deposits, and withdrawals. These transfers use Circle's Cross-Chain Transfer Protocol (CCTP), burning USDC on the source chain and minting it on the destination chain. The vaults also interact with the integrated, yield-generating protocols via protocol-specific [adapter contracts](https://github.com/contractlevel/yield-v2/tree/main/evm/src/modules/adapters). Each chain has adapter contracts for the respective Aave/Compound markets they support. These adapters provide the vaults a standardized interface for depositing, withdrawing, and reading TVL. The AdapterRegistry on each chain is where the vault fetches specific adapter contracts from.

The WorkflowRouter validates incoming CRE reports, routing authorized calls to that chain's vault.

### Offchain Components

Yieldcoin has a single [Chainlink CRE workflow](https://github.com/contractlevel/yield-v2/tree/main/cre/workflow), written in Go, that monitors (and advances) the protocol, with multiple scheduled and onchain-event driven triggers/handlers for initiating and progressing settlement and rebalance operations across chains.

To stay within CRE’s EVM-read quotas, the vaults expose operational getters ([Parent](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/vaults/ParentVault.sol#L634) and [Child](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/vaults/ChildVault.sol#L685)) that return the state the workflow needs in one call per vault.

Yieldcoin also has a [Relay API](https://github.com/contractlevel/yield-v2/tree/main/services/relay), built with Rust & deployed as a Cloudflare Worker, which fetches yield data for the CRE workflow to read. Originally, it filtered DefiLlama's response, which was too large for CRE to consume directly. Around launch, DefiLlama announced plans to charge for yield API access, so the relay was changed to read from Aave's API and calculate Compound rates from onchain directly.

PLACE SYSTEM ARCHITECTURE DIAGRAM HERE

## Yield Mechanics

As stated, Yieldcoin generates yield by supplying the underlying asset (USDC) to lending markets (Aave/Compound). Borrowers in these markets pay back the capital they borrow plus interest.

> It is easy to understand where the yield comes from.

Yield increases the value backing each Yieldcoin token, rather than increasing the holder's token balance.

A rebalance is an automated, protocol-level operation that moves funds from the previous strategy to a new strategy.

A strategy, ie Aave v3 on Avalanche or Compound v3 on Optimism, is defined as a [struct in the Yieldcoin Types library](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/libraries/Types.sol#L21) containing a `bytes32 protocolId`, that maps to a ProtocolAdapter on each chain via the AdapterRegistry, and a CCIP `uint64 chainSelector`.

The CRE workflow checks whether to rebalance at every configurable interval—which is currently daily.

The Relay API fetches/calculates yield data for each of the 12 supported pools a handful of times in the 10 minutes leading up to the CRE workflow's scheduled cron trigger for initiating rebalances. It caches the baseAPY per supported strategy. Strategy selection compares base lending yield, excluding secondary incentive rewards. Handling and distributing secondary rewards did not justify the extra logic for the initial production instantiation.

Compound v3 rewards are [claimable by a dedicated operator role](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/modules/adapters/CompoundV3Adapter.sol#L120), but their use is undecided. Aave incentive rewards are currently unhandled; support is left for a future upgrade.

The CRE workflow reads the APY data from the Relay, and compares the latest optimal strategy (the one with the highest APY) with the current active strategy. If the optimal is different to the active, and the optimal is [at least one percentage point higher](https://github.com/contractlevel/yield-v2/blob/main/cre/workflow/internal/rebalance/policy.go), the workflow will initiate an onchain rebalance, provided no operation or recovery is blocking it and pause/cooldown checks pass. Otherwise, the workflow will gracefully no-op, and skip rebalance. The workflow will also defer rebalance until the next scheduled trigger if the data fetched from the Relay API is stale (older than 15 minutes) or the Relay is unavailable. The 15-minute check uses the relay’s refresh timestamp. It does not independently check when Aave calculated its APY.

The one-percentage-point threshold is a simple way to avoid paying to move funds for small APY increases. It does not calculate whether the additional yield will cover the cost of moving.

When a rebalance completes, the protocol takes its [management fee](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/libraries/vaults/ParentVaultFeesLib.sol#L41) (which equals roughly 1% of TVL per year) by minting Yieldcoin tokens to its treasury based on time elapsed since the last rebalance. If no rebalance occurs, collection waits until the next completed rebalance. The elapsed time charged is capped at 365 days. The (rough) impact this has on the net APY for the user looks like: gross APY minus 1% = net APY, so if the active strategy is Aave v3 on Avalanche and delivering 6.5%, the user receives approximately 5.5%.

[Epoch pricing does not reserve uncollected management fees](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-018--management-fee-is-billed-against-a-point-in-time-share-snapshot-not-time-weighted-per-holder). Fee collection uses the authoritative share count at rebalance completion, so new depositors can bear fees for time before they entered, while users whose withdrawals settled earlier avoid that collection.

Chainlink CRE & CCIP fees are subsidized by the protocol. The protocol operator tops up each chain's vault with LINK reserves to pay CCIP fees. CRE fees were paid directly to Chainlink Labs.

The Yieldcoin TVL is read from the active strategy chain, including its protocol position and any attributable recovery funds.

## User Experience

An epoch is a period when users submit intents to deposit into and withdraw from Yieldcoin. Deposited USDC, and YIELD submitted for withdrawal, are escrowed on Parent. Users can cancel their intents while the epoch is still open. Once an epoch closes, its intents cannot be cancelled.

The minimum deposit is 1 USDC. Escrowed deposits are not positioned in a lending market until settlement. Shares submitted for withdrawal remain exposed to the strategy's gains (and losses) until the epoch closes.

Epoch settlement is an automated, protocol-level operation that prices all intents against a snapshot of the TVL, before bridging the net difference, if required, between the Parent chain and the active strategy (if the Parent is the strategy, settlement is atomic). Once crosschain operations have settled, users can claim their Yieldcoin (YIELD) or underlying asset (USDC) tokens.

Deposits offset withdrawals on Parent, reducing crosschain transfers and fees.

Deposit and withdraw intents can be submitted by 3rd parties on behalf of another, and claims can be executed on behalf of another. The beneficiary owns the position and receives the claimed tokens, regardless of who executes the claim.

_Note: Yieldcoin's production infra currently uses a private [allowlist](https://github.com/contractlevel/yield-v2/blob/main/evm/src/modules/Allowlist.sol) to gate deposit access. Withdrawals and claims are not subject to the allowlist, but still depend on settlement and pause controls._

Epoch settlement happens at every configurable interval — which is currently weekly (as the only user currently, this is often enough for me).

Users wait until the next epoch close, then for any crosschain settlement before claiming. Settlement can take longer if liquidity is unavailable, operations are paused, the net withdrawal is below the remote minimum, or a workflow continuation fails.

---

# Part II: Crosschain State Machine

Yieldcoin's crosschain state machine is built on 3 pillars: rebalance, epochs & recovery. Crosschain operations only happen at the protocol-level, not the user-level.

Parent tracks epochs, rebalances, and system-wide accounting. Each vault records any failed operations that need recovery on its chain.

Starting a crosschain operation does not mean it has completed. Parent needs confirmation before finalizing the epoch or active strategy and allowing subsequent settlement or rebalances. Otherwise, those operations could price against funds still in transit or awaiting deposit.

## Rebalance

Rebalances are tracked in the Parent state.

The [Rebalance struct](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/libraries/Types.sol#L115) contains:

```solidity
struct Rebalance {
    uint256 nonce;
    RebalanceState state;
    Strategy activeStrategy;
    Strategy pendingStrategy;
    uint256 lastRebalanceCompletedTimestamp;
}
```

`RebalanceState` can be `NONE` or `REBALANCING`. Each `Strategy` contains a `bytes32 protocolId` and a `uint64 chainSelector`.

`Rebalance.nonce` is incremented once per completed rebalance. There can only be 1 rebalance at a time. Whilst a rebalance is in progress, the nonce identifies that operation; otherwise, it identifies the next rebalance.

For a rebalance involving a Child, `pendingStrategy` is written with the new strategy and state becomes `REBALANCING`. `activeStrategy` remains the previous strategy until the rebalance completes, even whilst funds are in transit.

A TVL read from that chain can therefore omit funds in transit or already at the destination. Epoch settlement is blocked whilst a rebalance is in progress.

If the active strategy is on Parent and the new strategy is on a Child, the initial transaction withdraws from its adapter and sends the funds across CCIP. If the active strategy is on a Child, the `RebalanceInitiated` event triggers CRE to write to that Child to withdraw and move the funds.

Child-to-Child transfers go directly to the destination Child, without routing the funds through Parent.

Completion depends on where the new strategy is:

- If it is on a Child, a successful deposit emits `RebalanceDepositSuccess`, triggering CRE to call `completeRebalance` on Parent.
- If it is on Parent, successful receipt and deposit of the funds completes the rebalance in the receiving CCIP transaction.

If both strategies are on the same Child, CCIP is not used. Withdrawal and deposit are attempted in one transaction on that Child. A successful deposit emits the event that triggers CRE to complete the rebalance on Parent.

If both strategies are on Parent, the entire rebalance completes atomically within `initiateRebalance`. This path does not store `REBALANCING` or populate `pendingStrategy`.

When an asynchronous rebalance completes, `activeStrategy` is updated to the new strategy, `pendingStrategy` is cleared, and state becomes `NONE`. Every successful rebalance updates `lastRebalanceCompletedTimestamp`, increments the nonce, and collects the management fee through the [rebalance finalization logic](https://github.com/contractlevel/yield-v2/blob/main/evm/src/libraries/vaults/ParentVaultRebalanceLib.sol).

PLACE REBALANCE DIAGRAM HERE

## Epochs

Epochs collect deposit and withdrawal intents for settlement, and are tracked on Parent.

The [Epoch struct](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/libraries/Types.sol#L152) contains:

```solidity
struct Epoch {
    uint256 totalDepositAmount;
    uint256 totalShareBurnAmount;
    uint256 totalWithdrawClaimAmount;
    uint256 remainingDepositClaimAmount;
    uint256 remainingShareMintAmount;
    uint256 remainingShareBurnAmount;
    uint256 remainingWithdrawClaimAmount;
    uint256 openedAtTimestamp;
    EpochStatus status;
}
```

`EpochStatus` can be `NONE`, `OPEN`, `EXECUTING`, or `CLAIMABLE`. `NONE` is the default for an epoch that has not been opened.

Only one epoch is `OPEN` at a time. Only the previous epoch can be `EXECUTING` whilst crosschain settlement is pending. When an epoch is `CLAIMABLE`, users with outstanding intents from that epoch can claim their tokens.

For each epoch, `totalDepositAmount` is the sum of USDC deposit intents, reduced by cancellations. Conversely, `totalShareBurnAmount` is the sum of YIELD submitted as withdraw intents, also reduced by cancellations. `totalWithdrawClaimAmount` is the USDC allocated to withdrawals, calculated when the epoch closes and adjusted to actual withdrawal output where applicable.

When CRE calls `closeEpoch`, Parent calculates the deposit-share and withdrawal-asset allocations against the supplied TVL snapshot. Parent trusts this (CRE-supplied) value; it does not verify it against the strategy's onchain balance. This is a documented [trust assumption](https://github.com/contractlevel/yield-v2/blob/main/docs/security/THREAT_MODEL.md#33-cre-tvl-and-rebalance-decision-failure). The initial net flow is `totalDepositAmount - totalWithdrawClaimAmount`, using the withdrawal allocation calculated at close.

- If the net flow is zero, the epoch becomes `CLAIMABLE` without moving funds, regardless of where the strategy is.
- If the strategy is on Parent, a positive net flow is deposited locally, or a negative net flow is withdrawn locally. Settlement completes atomically and the epoch becomes `CLAIMABLE`.
- If the strategy is on a Child, a nonzero net flow leaves the epoch `EXECUTING` until the remote operation settles.

For a remote net deposit, the initial transaction sends the net difference across CCIP from Parent to the active strategy chain. When the strategy deposit is successful, `EpochDepositToStrategySuccess` triggers CRE to call `completeEpochDeposit` on Parent with the amount received on the destination and accepted by its adapter. If the received amount is less than the amount sent, such as when CCIP token-pool fees are deducted, Parent reduces the epoch’s share allocation accordingly. The epoch then transitions to `CLAIMABLE`.

For a remote net withdrawal, Parent emits `EpochWithdrawExecuting`. CRE writes to the active strategy Child to withdraw the net difference and send it across CCIP to Parent. Receipt of the funds finalizes the withdrawal allocation and transitions the epoch to `CLAIMABLE`.

At the end of a successful `closeEpoch` transaction, Parent increments the epoch nonce and opens the next epoch, even if the closed epoch is still `EXECUTING`. Users can submit new intents, but the next epoch cannot close whilst the previous one is still executing.

Epoch closing is implemented in [ParentVaultEpochLib](https://github.com/contractlevel/yield-v2/blob/main/evm/src/libraries/vaults/ParentVaultEpochLib.sol).

PLACE EPOCH SETTLEMENT DIAGRAM HERE

## Accounting & Claims

For an existing share supply, epoch settlement calculates the aggregate allocations as:

```text
newShares = floor(totalDepositAmount * totalShares / tvl)
totalWithdrawClaimAmount = floor(totalShareBurnAmount * tvl / totalShares)
```

Both calculations use the TVL snapshot and share count before the epoch's deposits and withdrawals are settled. They use the ratios directly, avoiding the additional rounding that would come from first calculating a price per share and then using it to calculate allocations.

[ParentVaultMathLib](https://github.com/contractlevel/yield-v2/blob/main/evm/src/libraries/vaults/ParentVaultMathLib.sol) uses full-precision multiplication and division, avoiding intermediate multiplication overflow when the final result fits in `uint256`.

When `totalShares` is 0, settlement rejects withdrawal intents and calculates the initial deposit allocation using the share and asset precisions:

```text
newShares = floor(totalDepositAmount * sharePrecision / assetPrecision)
```

For 18-decimal YIELD and 6-decimal USDC, 1 USDC initially allocates 1 YIELD. Settlement reverts if TVL is 0 whilst shares remain outstanding, if the scaled price per share rounds to 0, or if the deposit allocation cannot support at least one smallest share unit per minimum deposit amount.

Production uses a permanent seed position to prevent the share supply being depleted; the reason and deployment procedure are discussed in Part III.

At epoch close, Parent updates its authoritative share count:

```text
totalShares = totalShares + newShares - totalShareBurnAmount
```

The YIELD tokens allocated to deposits are minted when users claim. Escrowed withdrawal shares are burned when users claim their USDC. Unclaimed deposit shares are already included in the authoritative count, and shares awaiting withdrawal claims are already excluded. The token's `totalSupply()` can therefore differ from Parent's `totalShares`. Remote deposit reconciliation can reduce the allocated shares and authoritative count before claims become available.

Remote deposit shortfalls are borne by that epoch's depositors. The adjusted share allocation uses the shortfall relative to total deposits, not just the net amount bridged. For net withdrawals, the final USDC claim pool is `totalDepositAmount + actualReceivedAmount`, so that epoch's withdrawers receive any shortfall or surplus in the withdrawal output.

The adapters reject zero withdrawal output or shortfalls exceeding 100 USDC base units (0.0001 USDC). Child-side withdrawal failures enter recovery; Parent-local failures revert atomically. Smaller rounding differences can still reach settlement.

USDC allocated to withdrawal claims stays on Parent until claimed. Like escrowed deposits, these funds are excluded from strategy TVL.

The remaining amount counters are populated during settlement:

- `remainingDepositClaimAmount` begins as `totalDepositAmount`, and decrements as each user claims their Yieldcoin share tokens, taking away the amount of USDC they deposited.
- `remainingShareMintAmount` begins as the allocated deposit shares, and decrements as each user claims their YIELD tokens.
- `remainingShareBurnAmount` begins as `totalShareBurnAmount`, and decrements as each user claims their USDC, taking away the amount of YIELD they submitted as withdraw intents.
- `remainingWithdrawClaimAmount` tracks the USDC left to distribute from `totalWithdrawClaimAmount`, and decrements as each user claims their USDC. For net withdrawals, these amounts reflect the actual strategy/CCIP output once settlement completes.

Claims use the remaining pools, rather than recalculating against live TVL. For non-final claimants:

```text
shareMintAmount = floor(userDepositAmount * remainingShareMintAmount / remainingDepositClaimAmount)
withdrawAmount = floor(userShareBurnAmount * remainingWithdrawClaimAmount / remainingShareBurnAmount)
```

The last claimant on each side receives the entire remaining output pool. This distributes the rounding remainder instead of leaving it behind after all claims have been processed.

The deposit claim and share mint counters should reach 0 together. A positive withdrawal pool reaches 0 with the final share claim. If the epoch's entire withdrawal allocation rounds to 0 at settlement, shares can remain to be burned with no USDC to distribute. Individual dust claims may also receive 0 USDC while their shares are burned; the rounded-off value remains in the pool for the remaining claimants. This is an accepted, documented [known issue](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-003--dust-withdraw-intents-can-round-down-to-a-zero-asset-claim).

Each claim consumes the user's entire entry for that epoch and deletes it, preventing a second claim against the same intent. The claim calculations, counter updates, minting, and burning are implemented in [ParentVaultUserEpochLib](https://github.com/contractlevel/yield-v2/blob/main/evm/src/libraries/vaults/ParentVaultUserEpochLib.sol).

## Recovery

A recovery mode records a failed operation so it can be retried later. The transaction storing that recovery succeeds, even though a strategy call or CCIP send within it failed.

[`RecoveryMode`](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/libraries/Types.sol#L49) can be:

```solidity
NONE
REBALANCE_DEPOSIT
REBALANCE_WITHDRAW
EPOCH_DEPOSIT
EPOCH_WITHDRAW
CCIP_SEND
```

Each non-`NONE` recovery mode specifies an attempted operation:

- `REBALANCE_DEPOSIT` is an attempt to deposit into a new strategy during a rebalance. Its saved state contains the `rebalanceNonce` and amount to deposit.
- `REBALANCE_WITHDRAW` is an attempt to withdraw the entire position from the old strategy during a rebalance. Its saved state contains the `rebalanceNonce` and target `Strategy` to continue into after withdrawal succeeds.
- `EPOCH_DEPOSIT` is an attempt to deposit the received epoch net flow into the active strategy. Its saved state contains the `epochNonce` and actual amount received for deposit.
- `EPOCH_WITHDRAW` is an attempt to withdraw the epoch's net difference from the active strategy. Its saved state contains the `epochNonce` and amount to withdraw.
- `CCIP_SEND` is an attempt to send a rebalance or epoch net withdrawal amount across CCIP. Its saved state contains the amount to bridge, epoch or rebalance nonce, destination chain selector, target protocol ID (only used for rebalances), and CCIP transaction type: `EPOCH_NET_WITHDRAW` or `REBALANCE`. Only Childs store this recovery mode.

Each vault can have only one active recovery mode. In the normal epoch/rebalance flow, recovery should only be pending on one chain at a time. Normal operations on that vault that require no pending recovery will revert until it is cleared.

### Parent and Child Recovery

`REBALANCE_DEPOSIT` is the only non-`NONE` recovery mode supported on Parent. It is used when funds arrive from a crosschain rebalance but the deposit into Parent's new strategy fails. The receive transaction retains the funds and records recovery, rather than reverting the entire receive attempt.

Parent-local epoch and rebalance failures revert atomically. A failed local withdrawal, local deposit, or outbound CCIP send rolls back the transaction, including its accounting changes. No recovery state needs to be stored for that attempt.

Childs execute after Parent has already committed the epoch or rebalance operation. A failed strategy deposit or withdrawal, or a failed outbound CCIP send, can therefore be recorded for recovery without trying to undo the earlier Parent transaction. For example, a lending market may be paused, or the Child may not have enough LINK to pay CCIP fees.

Failed deposits leave the assets in the vault. Failed withdrawals leave the position in the lending protocol. Failed CCIP sends leave the withdrawn assets in the sending vault.

Not every failure is stored as recovery. Invalid configuration can revert, and a CCIP `TokenMaxCapacityExceeded` error is rethrown because retrying the same amount cannot overcome the token pool's capacity ceiling.

### Executing Recovery

`executeRecovery()` is permissionless and takes no arguments. Anyone can call it on the vault with pending recovery, using the saved state. There is no recovery operator role, and the caller cannot choose a different amount, recipient, or strategy. Recovery still uses the vault's configured adapters and crosschain peers.

The function reverts if no recovery is active or the vault is paused. If the retried step reverts, the transaction rolls back and the recovery state remains available for another attempt.

Withdrawal recovery requires the requested withdrawal to succeed within the adapter’s rounding tolerance. It does not progressively withdraw whatever liquidity is available, so insufficient market liquidity can keep recovery pending.

When a step succeeds, its recovery state is cleared and the original operation continues. This can lead to another recovery mode: a recovered withdrawal might succeed, but the subsequent deposit or CCIP send might fail. If that failure is caught, the vault stores recovery for the next step instead of repeating the withdrawal. Otherwise, the entire retry reverts, including the withdrawal, and the original recovery remains pending.

A successful deposit recovery on a Child emits the same success event used by the normal workflow, allowing CRE to continue settlement or complete the rebalance on Parent. Successful rebalance-deposit recovery on Parent completes the rebalance in the recovery transaction. Successful CCIP-send recovery submits the saved message; destination execution still needs to complete.

Stored recovery is separate from retrying a reverted CCIP receive transaction. If the receive transaction reverts, its application state changes roll back. If it catches a failed operation and stores recovery, the receive transaction succeeds and `executeRecovery()` handles the remaining step.

Each vault exposes `getRecoveryMode()` for monitoring. `NONE` means no recovery is pending on that vault. A stored recovery does not schedule its own retry; someone must call `executeRecovery()` once conditions allow.

If the CRE workflow does not submit a continuation, Parent can remain pending without any stored recovery. `executeRecovery()` cannot resolve that case. The operator has no standing authority to call the lifecycle functions directly; those roles are held by WorkflowRouters. Manual continuation requires the relevant role, with a temporary grant subject to the three-day timelock.

The [monitoring dashboard](https://yield.contractlevel.com/monitor) shows crosschain state, and recovery can be submitted manually from an EOA on the affected chain. Production monitoring is discussed in Part IV.

If normal recovery cannot resolve an operation, the response depends on the failure. The preference is the least effort and risk: a temporary role grant where sufficient, before considering an upgrade. Administrative powers and their delays are discussed in Part III.

## Operational Execution

Broadly speaking, operations are mutually exclusive: a rebalance will not initiate if the previous epoch is still `EXECUTING`, and an epoch will not close if a rebalance is `REBALANCING`. Users can still submit intents into the open epoch whilst these protocol-level operations are pending.

This prevents the active strategy changing during settlement, or a new epoch being priced whilst strategy funds are in transit.

Rebalance initiation and epoch closing are both initiated by cron-triggered CRE executions. The workflow mirrors contract-level checks as defense in depth, and so as not to waste gas on a reverting contract call. The contracts still enforce their own checks when the report arrives.

Epoch closing requires a nonempty epoch that has been open for at least 1 hour. Rebalance initiation requires at least one completed epoch and a 1-hour cooldown since the previous rebalance completed. These contract minimums are separate from the configured weekly settlement and daily rebalance checks. A remote epoch net withdrawal must also be at least 1 USDC; otherwise, closing reverts and the epoch stays open.

An epoch with no intents stays open, so epoch nonces do not necessarily advance every week.

The [CRE guards](https://github.com/contractlevel/yield-v2/blob/main/cre/workflow/workflow.go) block scheduled operations if any configured vault is paused or recovering. Event handlers retain the pause checks but allow processing during recovery, with each handler and contract validating whether its particular operation can proceed. A blanket recovery block on event handling could prevent an existing operation from completing.

### CCIP Messages

Incoming CCIP calls must come from the configured Chainlink router, and the message’s sender must match the registered vault for its source chain. Each message must carry exactly one nonzero USDC transfer. Parent accepts net withdrawals and rebalances from the active strategy chain. Childs accept epoch net deposits from Parent and rebalances from registered vaults. Receipt also reverts whilst the vault is paused or has pending recovery. The message must be retried through CCIP after that condition is cleared.

### Nonces

Parent's epoch and rebalance lifecycle calls include the expected operation nonce, so an instruction intended for one operation cannot execute against a later one. Completion calls also identify the operation they are completing.

ChildVaults track the last epoch and rebalance nonce they handled, rejecting equal or older ones. Childs differ from Parent because they do not necessarily participate in every rebalance or epoch, so valid nonces can skip values. When an attempted operation stores recovery, its nonce remains handled; the saved operation continues through recovery rather than being submitted again as a new operation. If the transaction reverts, its nonce update rolls back too.

### CRE Trigger Events

The workflow has two scheduled handlers and four event-driven handlers:

| Trigger                                 | CRE action                                                                                  |
| --------------------------------------- | ------------------------------------------------------------------------------------------- |
| Epoch cron                              | Read the active strategy TVL and submit `closeEpoch` on Parent.                             |
| Rebalance cron                          | Compare strategy APYs and submit `initiateRebalance` on Parent if a rebalance is warranted. |
| Parent's `RebalanceInitiated`           | Submit `executeRebalance` on the active strategy Child, if the source strategy is remote.   |
| Parent's `EpochWithdrawExecuting`       | Submit `executeEpochWithdraw` on the active strategy Child.                                 |
| Child's `RebalanceDepositSuccess`       | Submit `completeRebalance` on Parent.                                                       |
| Child's `EpochDepositToStrategySuccess` | Submit `completeEpochDeposit` on Parent with the actual deposit amount.                     |

The event handlers check the emitting chain and vault, operation nonce, and relevant state before submitting their reports. The WorkflowRouter then validates the report before dispatching the call to the vault.

Epoch settlement against a Parent-local strategy, and Parent-to-Parent rebalances, complete atomically in their initial transaction. Inbound CCIP epoch withdrawals and successful rebalance deposits on Parent finalize in the receiving transaction. Child deposit success events trigger CRE to write back to Parent, including when those deposits succeed through recovery.

---

# Part III: Security Engineering

Security has been a major part of the development process. This section covers the testing, formal verification, reviews, and issues found during development.

## Development Approach

Before writing code, the execution paths were mapped out as written sequences, including failures and recovery. Unit tests were written alongside the implementation, organized with shared [BaseTest files](https://github.com/contractlevel/yield-v2/blob/main/evm/test/BaseTest.t.sol), dedicated folders per contract, files per function, and tests per path.

Unit tests achieved 100% line, statement, branch, and function coverage reported by `forge coverage` for the production contracts at that stage. Integration and fork tests followed, before the invariant suite. Foundry invariants and comprehensive Certora verification were already part of the (Contract Level) development process on previous projects, including v1. For v2, this was expanded to Chimera to learn the framework and run the same suite through additional fuzzers.

The state-machine properties were derived from the architectural design before implementation. Solvency (having enough assets to cover the system's obligations) was also an existing invariant in v1. The general requirements were established first; the handlers, ghost accounting, harnesses, and specifications expressed them in the different testing and verification environments.

Security-focused AI reviews were used throughout development, alongside static analysis with Slither and Aderyn, which were useful for cleaning up the codebase as it developed. Findings were manually reviewed and either fixed, rejected, or documented as accepted behavior and limitations.

## Execution Paths, Tests & Documentation

The tests cover successful execution, rejected calls, and failure and recovery paths. For crosschain operations, this includes checking which state changes should survive a caught failure and which should revert with the transaction.

For example, the ChildVault's [executeEpochWithdraw tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/unit/child-vault/execute-epoch-withdraw/executeEpochWithdraw.t.sol) cover authorization, pauses, invalid nonces, pending recovery, strategy withdrawal failures, and bridging failures. If the strategy withdrawal fails, the handled nonce is retained and withdrawal recovery is stored. If withdrawal succeeds but bridging fails, the vault generally stores CCIP send recovery. The tests check the resulting balances, nonce, recovery state, and events.

The [integration tests](https://github.com/contractlevel/yield-v2/tree/main/evm/test/integration) exercise operations across the contracts, including the rebalance routes, local and remote epoch settlement, claims, cancellations, and recovery. Local crosschain tests deploy the infrastructure against a [fork of Chainlink's CCIP Simulator](https://github.com/contractlevel/chainlink-local) (that enables USDC/CCTP support), and mock lending protocols (in place of Aave and Compound).

The [fork tests](https://github.com/contractlevel/yield-v2/tree/main/evm/test/fork) cover protocol adapters against deployed lending contracts, deployment configuration, and crosschain settlement and recovery using CCIPLocalSimulatorFork.

Yieldcoin's production codebase contains security-relevant documentation to assist ongoing development and external audits. Documentation was written alongside development:

- [Known Issues](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md) lists accepted tradeoffs and limitations, along with reasons and/or current mitigations.
- [Threat Model](https://github.com/contractlevel/yield-v2/blob/main/docs/security/THREAT_MODEL.md) describes the threat surfaces of the system and how they are bounded.
- The [Invariants Catalog](https://github.com/contractlevel/yield-v2/blob/main/docs/security/INVARIANTS.md) identifies properties to preserve and tracks how they have been tested or verified. Property IDs connect the documentation to assertions in the Chimera and Certora suites, with coverage boundaries and outstanding verification work recorded alongside them.
- The [Access Control Matrix](https://github.com/contractlevel/yield-v2/blob/main/docs/security/ACCESS_CONTROL_MATRIX.md) lists roles in the system, what actions they are authorized to perform, and why.
- [Audit History](https://github.com/contractlevel/yield-v2/blob/main/docs/security/AUDITS.md) links to external audits, relevant commits, and sections of the codebase that have not been externally audited.
- [Execution Paths](https://github.com/contractlevel/yield-v2/blob/main/docs/protocol/PATHS.md) describes the crosschain settlement and rebalance paths, depending on the operation and current strategy.
- [Architecture](https://github.com/contractlevel/yield-v2/blob/main/docs/protocol/ARCHITECTURE.md) gives a high-level overview of the system components.
- [Design Decisions](https://github.com/contractlevel/yield-v2/blob/main/docs/protocol/DECISIONS.md) explains decisions that may not be clear from the implementation and the rest of the documentation.

## Chimera Invariant Suite

The initial implementation of Yieldcoin contained a critical mint-calculation bug uncovered with Foundry invariant testing and Certora formal verification, discussed in [this earlier article](https://medium.com/@contractlevel/chromion-hackathon-yieldcoin-mint-calculation-bug-d314e9dc623f).

The production implementation uses the [Chimera Framework](https://github.com/Recon-Fuzz/chimera) for property/invariant testing because Chimera enables multiple fuzzing tools to run against the same invariant suite/assertions. Foundry, Medusa, and Recon-fuzzer were used.

User and system operations are executed in random sequence. Foundry checks the global invariants after each handler call; Medusa and Recon-fuzzer run in assertion mode, checking global properties when their functions are selected within a sequence. A deposit, cancellation, withdrawal, epoch settlement, rebalance, or recovery can change the state in which the next operation executes. The suite checks accounting and state-machine properties across those sequences, alongside assertions about individual transitions.

### Setup & Actors

The [Setup contract](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/Setup.t.sol) reuses the integration-test deployments to simulate the Yieldcoin system locally: one Parent and two Childs, their vaults, routers, registries, protocol adapters, and the YIELD token. It uses the simulator and mocks described above. Two Childs allow Child-to-Child routes as well as Parent-to-Child and Child-to-Parent routes.

Setup configures the workflow routes, funds the mock protocols, and checks the initial state: epoch and rebalance nonces, the open epoch, zero share supply, no pending recovery, and the configuration of proxies and implementations.

The lending mocks were [updated](https://github.com/contractlevel/yield-v2/commit/ec71c89) to handle `type(uint256).max` as a full-position withdrawal, updating balances accordingly. This let rebalance sequences withdraw the accumulated position without manually configuring each withdrawal output.

The [actor model](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/ghosts/ActorGhosts.t.sol) provides four funded users with token approvals. Fuzzed seeds select an actor, and third-party operations can select a distinct payer, beneficiary, or caller. This allows the suite to check that funding an operation, owning its position, and executing its claim do not get confused.

### Target Functions & Handlers

[TargetFunctions](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/TargetFunctions.t.sol) defines the handled/targeted functions executed during runs:

- User functions: `deposit`, `depositFor`, `cancelDeposit`, `withdraw`, `withdrawFor`, `cancelWithdraw`, `claimShares`, `claimSharesFor`, `claimAsset`, and `claimAssetFor`.
- Protocol operations: `closeEpoch` and `initiateRebalance`.
- Admin operations: `forceCancelDeposit` and replacement of an active adapter's registry entry.
- Permissionless recovery: `executeRecovery`.

Handlers prepare arguments and state before calling the contracts. Fuzzed deposit amounts are bounded between the minimum deposit and 1 million USDC. Withdrawals are bounded by available shares. Claim handlers select epochs with an outstanding position, and helpers can deposit, settle, and claim shares for an actor who needs them. Time is advanced past epoch minimums and rebalance cooldowns where needed.

Without this preparation, random calls would repeatedly fail on missing balances, empty positions, or timing restrictions. Preparing those prerequisites lets sequences reach settlement, claims, rebalances, and recovery. It also defines what the fuzzer can explore: these are deliberately constructed operations, and a handler can execute several contract calls.

Invalid calls are also asserted. The epoch-close handler checks rejection of empty epochs, premature closing, zero TVL with outstanding shares, and allocations that would mint too few shares. Other checks exercise unauthorized calls, invalid workflow reports, missing routes, replayed nonces, and attempts to overwrite pending recovery. Expected failures are checked for both rejection and preservation of the relevant state.

Workflow helpers submit reports through WorkflowRouter and perform the corresponding Child execution or Parent completion calls. The Go workflow and DON are not running inside the fuzzer; the suite supplies their calls and TVL inputs.

For remote net deposits, the test's close-epoch workflow configuration authorizes both `closeEpoch` and `completeEpochDeposit`. The handler submits completion through WorkflowRouter after a successful destination deposit, or after deposit recovery succeeds.

### Transition Assertions & Ghost Accounting

Global invariants check that a state is valid; transition assertions compare changes between states. A nonce can remain positive whilst incorrectly decreasing, so checking positivity alone would miss that error. The nonce monotonicity checks in BeforeAfter use Chimera's `lte` assertions, so violations are reported as assertion failures by all three fuzzers.

[BeforeAfter](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/BeforeAfter.t.sol) captures balances, nonces, TVL, authoritative shares, user positions, and epoch counters around operations. Handler-local assertions then check the expected changes. For example, a successful deposit must increase both the user's deposit entry and the epoch total by the supplied amount, without changing the epoch nonce:

```solidity
eq(_after.epochNonce, epochNonce, "EPOCH-005: deposit changed epoch nonce");
eq(
    _after.currentEpochTotalDepositAmount,
    _before.currentEpochTotalDepositAmount + amount,
    "EPOCH-005: deposit did not increase current epoch total"
);
eq(
    _after.actorCurrentEpochDepositAmount,
    _before.actorCurrentEpochDepositAmount + amount,
    "EPOCH-005: deposit did not increase actor current epoch deposit"
);
```

[Ghost accounting](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/ghosts/EpochGhosts.t.sol) is test-only bookkeeping. It tracks deposits and cancellations by actor and epoch, escrowed withdrawal shares, claimed assets, allocated shares, and outstanding withdrawal obligations. The tests compare contract state with this record of the operations performed.

For `depositFor`, the ghost records the deposit against the beneficiary while tracking the value supplied by the payer. For `withdrawFor`, shares leave the payer, but the withdrawal position belongs to the beneficiary. Separate balance and ownership assertions check that claims pay the beneficiary regardless of who calls them.

For example, a sequence can include one actor depositing USDC, another submitting existing YIELD for withdrawal, and epoch settlement offsetting the amounts before moving any net assets. A third actor can then execute the withdrawal claim on the beneficiary's behalf. The ghost tracks the deposit, withdrawal shares, and outstanding USDC obligation. The third-party claim handler checks the beneficiary's payment, unchanged caller balance, and cleared position; separate global properties check the remaining pools and accounting.

The ghost also tracks fee dilution and rounding when checking user entitlements. Some values, such as the share allocation recorded at settlement, come from contract state; others are accumulated from handler inputs. These serve different checks: preserving a recorded allocation does not independently establish that the original allocation was calculated correctly.

### Global Properties

[Properties](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/Properties.t.sol) contains the global assertions. These include:

- Parent's USDC balance covers tracked claimable withdrawal obligations, and its YIELD balance covers accounted withdrawal escrow.
- Current-epoch deposit totals match the deposit ghost, and closed epochs retain their recorded deposit and withdrawal totals.
- Remaining claim pools stay bounded. Deposit amount and share-allocation counters reach zero together; no withdrawal assets remain after all withdrawal shares have been processed.
- The current epoch is open, settled epochs remain claimable, and a rebalance cannot overlap an executing epoch.
- Outside an active rebalance, the active adapter belongs to the active strategy chain, with no active adapter on the other vaults.
- Recovery modes agree with their stored payloads, pending Child recovery uses the handled nonce, and CCIP-send recovery is backed by USDC held in the vault.
- Vault TVL includes the protocol position and recovery funds attributable to the relevant phase.
- Management-fee shares are accounted for in the treasury, and token supply reconciles with the authoritative share ledger.

Chimera's SOLV-001 checks claimable withdrawal backing. The stronger Certora version also accounts for refundable open deposits, retained executing-epoch funds, and rebalance-deposit recovery, as discussed below.

That last share-accounting property accounts for minting and burning at claim time:

```text
token totalSupply = authoritative totalShares
                 - pending deposit share mints
                 + pending withdrawal share burns
```

The suite also checks that modeled user entitlements cover deposited principal after fees and rounding in the lossless mock environment. That property skips pending recovery and excludes gift participants from its per-user principal comparison; third-party funding has separate conservation checks. It is an accounting check under those assumptions, not a guarantee against lending-protocol losses.

### Failure & Recovery Sequences

The recovery handler can either stage a failure or resolve existing recovery. Scenarios include failed strategy deposits, withdrawals, and outbound CCIP sends, across epoch settlement and rebalance routes.

Failure staging and recovery execution were [split into separate steps](https://github.com/contractlevel/yield-v2/commit/0c72d95), so recovery could remain pending between handler calls. Global properties could then check that pending state before a later call resolved it.

While recovery is pending, the handler checks that blocked operations cannot proceed or overwrite it. A failed retry is induced, then the saved recovery payload, nonce, and attributable balance are checked for preservation. After removing the injected failure, recovery is executed and the suite checks the cleared state and resulting settlement or rebalance. Replaying the handled command must still fail after recovery.

This exercises both the state committed when a failure is caught and the rollback when a retry reverts. These are safety properties: they check that operations preserve valid state and accounting. They do not establish liveness, such as whether a lending market becomes withdrawable or CCIP eventually delivers. Some handlers resolve recovery before proceeding with another operation, so the suite does not explore arbitrary message scheduling or every possible period of inactivity.

### Running the Same Suite Through Different Fuzzers

[CryticToFoundry](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/CryticToFoundry.t.sol) selects the handler functions for Foundry and uses Chimera's Foundry assertions. [CryticTester](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/chimera/CryticTester.t.sol) exposes the same scaffolding with Crytic assertions for Medusa and Recon-fuzzer. Checks such as `eq`, `lte`, and `t` become Foundry assertions in one wrapper and Solidity `assert` failures in the other.

The current [Foundry configuration](https://github.com/contractlevel/yield-v2/blob/main/evm/foundry.toml) specifies 3,000 runs at a depth of 15 handler calls. The [Medusa](https://github.com/contractlevel/yield-v2/blob/main/evm/medusa.json) and [Recon/Echidna](https://github.com/contractlevel/yield-v2/blob/main/evm/echidna.yaml) configurations use sequences of 100 calls. A handler can perform several protocol calls, so sequence depth is not the number of individual protocol transactions exercised.

Foundry also uses `fail_on_revert = true`. Unexpected handler reverts fail the run. Expected rejections are caught and checked explicitly, allowing the handler to continue. This helps prevent runs from passing whilst most operations simply revert before reaching useful states.

Medusa and Recon-fuzzer use coverage feedback and a saved corpus of inputs and sequences. Sequences that reach new code can be retained and mutated during further exploration. Both existing corpora and fresh campaigns were used.

Runs were local, generally lasting 5–10 minutes. Traces were inspected to check that the handlers were reaching settlement, claims, and recovery, rather than repeatedly rejecting calls.

Whilst Chainlink ACE was integrated for much of pre-audit development, it required `via_ir = true`. Full test-suite runs, including the build and Foundry invariants, took roughly an hour. The Recon-fuzzer process took roughly twice as long.

The handlers, ghost accounting, and properties stay together as the suite evolves. Fork tests provide separate coverage against deployed lending contracts; the local invariant suite does not reproduce live protocol liquidity, USDC issuer controls, or CCIP/DON availability.

### Donation Finding

[Commit `5afbae4`](https://github.com/contractlevel/yield-v2/commit/5afbae4) added a donation handler that increased strategy TVL without minting YIELD. Donations could then be interleaved with deposits, withdrawals, claims, and epoch closes. Foundry exposed the failure, and the call trace and logs were used to investigate it.

The failure was in the deposit-side remaining counters, identified at the time as EPOCH-009 (now EPOCH-008 in Chimera):

```solidity
(epoch.remainingDepositClaimAmount == 0)
    == (epoch.remainingShareMintAmount == 0)
```

A donation could make TVL large relative to the outstanding share count. A later deposit's share allocation could then round down to zero at settlement, leaving a nonzero deposit amount to claim but no shares to distribute. The invariant detected that mismatch.

The property already existed, but the donation handler made the failing state reachable in the suite.

The donation issue was the only bug identified through the v2 Chimera suite.

The following day's [commit `b3965ac`](https://github.com/contractlevel/yield-v2/commit/b3965ac) added diagnostics around the failing property, restricted donations to an operator, and added a settlement guard against allocating too few shares for minimum-size deposits. A regression test checked that settlement reverted, the epoch stayed open, and the depositor could cancel.

The donation entry point and handler were [later removed](https://github.com/contractlevel/yield-v2/commit/230bb94). Supported lending markets still allow third parties to supply assets on behalf of an adapter, increasing its reported TVL without minting YIELD. That remaining mechanism, with mitigation/acceptance rationale is documented as [KI-008](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-008--strategy-tvl-can-include-permissionless-third-party-supplies).

### Isolated Claim Checks With Halmos

Alongside stateful fuzzing, [Halmos checks](https://github.com/contractlevel/yield-v2/blob/main/evm/test/invariant/halmos/ClaimSolvency.t.sol) use symbolic counter values to test isolated claim arithmetic. A dedicated harness sets up a claimable epoch directly, then calls the claim function without the crosschain topology.

The deposit check covers only the final claimant receiving all remaining shares and exhausting both counters; it does not cover partial deposit claims. The withdrawal check establishes that no assets remain once all withdrawal shares have been processed. Its assertion deliberately permits zero remaining assets with shares still awaiting a claim.

These checks cover symbolic inputs within their stated assumptions, including `uint128` bounds on the remaining pools. They do not establish that every supplied state is reachable through the full protocol, or prove the entire settlement lifecycle.

## Certora Formal Verification

The Certora suite checks successful execution, rejected calls, access control, configuration, accounting, and state-machine properties.

### Rules, Invariants & Harnesses

The [Certora suite](https://github.com/contractlevel/yield-v2/tree/main/evm/certora) is organized into specifications, harnesses, and run configurations for the vaults, share token, registry, workflow router, allowlist, protocol adapters, and libraries. Shared BaseVault and ProtocolAdapter behavior has separate specifications, alongside contract-specific behavior.

CVL rules use symbolic callers, arguments, and starting state to check an operation's conditions and expected results. Global invariants describe relationships that must survive calls across the contract. Parametric rules take a symbolic method and arguments, checking a transition property across the selected production methods without repeating it for each function.

[ParentVault.rules.spec](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/vaults/ParentVault.rules.spec) uses a harness for function-specific checks. The [ParentVault invariants](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/vaults/ParentVault.invariants.spec) target the production contract directly, so arbitrary-method checks do not accidentally include harness setters and helpers. Library specifications check isolated internal behavior, while entry-point rules check the vault's authorization, dispatch, and resulting state.

### Checking Individual Paths

Success and rejection paths are specified separately. For example, the withdrawal-claim success rule requires a claimable epoch, an outstanding withdrawal, sufficient backing, and unpaused, non-reentrant execution. It calculates the expected payout, including the final-claimant remainder, then checks:

- The call succeeds and returns the expected amount.
- The user's withdrawal entry is cleared.
- Remaining asset and share-burn counters decrease by the correct amounts.
- Parent's escrowed shares are burned and its USDC balance decreases by the payout.
- The beneficiary's USDC balance increases by that amount.
- The withdrawal event is emitted once with the correct epoch, beneficiary, and amount.

Ordinary CVL calls discard reverting executions. Using `@withrevert` exposes the result through `lastReverted`, so success rules explicitly assert that the call succeeds and rejection rules assert that it reverts.

Rejection rules establish the other relevant prerequisites before testing a particular guard. For example, the unauthorized forced-cancellation rule supplies an open epoch and an existing deposit, then requires that the caller lacks the cancellation role. A revert caused only by a missing deposit would not demonstrate the authorization check.

### Solvency Across Settlement Phases

Parent's liquid backing requirement changes as an epoch progresses. Checking only that Parent holds enough USDC for currently claimable withdrawals would omit refundable open deposits and funds retained during crosschain settlement.

`SOLV_001_parentCoversReservedLiquidObligations` expresses the stronger relationship:

```text
Parent USDC balance >= claimable withdrawal obligations
                     + current OPEN epoch deposits
                     + retained backing for the previous EXECUTING epoch
                     + pending rebalance-deposit recovery
```

For an executing epoch, the retained backing is `min(totalDepositAmount, totalWithdrawClaimAmount)`. With a remote net deposit, Parent keeps the withdrawal portion and sends the excess deposits. With a remote net withdrawal, Parent keeps the deposits whilst awaiting the strategy proceeds.

The reservation changes with the operation. Closing an epoch converts open-deposit backing into executing or claimable backing. Completing a remote deposit makes the retained withdrawal funds claimable. Receiving a remote withdrawal adds the proceeds before the claim pool becomes available. Successful rebalance-deposit recovery removes both the local recovery funds and their reservation.

This is a liquid-backing property: it checks that funds reserved for local obligations on Parent are not consumed by another operation. Funds deployed to the active strategy are outside this property.

Combining all settlement branches and symbolic arithmetic in one check was prohibitively slow. `closeEpoch` is therefore excluded from the broad SOLV-001 preservation check. Separate rules check zero net flow, local net deposits, and remote net deposits. Net-withdrawal preservation is addressed compositionally through the vault's dispatch rules and the epoch library's settlement rules.

### Ghost Sums & Storage Hooks

The vaults use ERC-7201 namespaced storage. Mutable state sits in storage structs accessed through an assembly pointer to the namespace's fixed slot, rather than ordinary contract-level state variables. [ParentVaultStore](https://github.com/contractlevel/yield-v2/blob/main/evm/src/vaults/ParentVaultStore.sol) declares the namespace with `@custom:storage-location erc7201:yieldcoin.storage.ParentVault`.

The relevant Certora configurations enable extraction and use of these storage annotations:

```json
"storage_extension_annotation": true,
"extract_storage_extension_annotation": true
```

This exposes the namespace to CVL as `currentContract.ext_yieldcoin_storage_ParentVault`, Certora's name for the namespaced struct, so hooks can refer to individual epoch counters and user entries. The corresponding configuration and hooks for YieldcoinShare were added in [commit `1776470`](https://github.com/contractlevel/yield-v2/commit/1776470).

The formal model needs to account for every user and epoch, without iterating over a fixed actor list. CVL ghost mappings mirror relevant storage fields, and `Sstore` hooks update aggregate sums whenever those fields change. Initial-state axioms start the sums at zero; they do not assume those sums remain zero during later operations.

For example, the pending-share-mint sum is maintained by this hook:

```cvl
hook Sstore currentContract.ext_yieldcoin_storage_ParentVault.s_epochs[KEY uint256 epochNonce].remainingShareMintAmount
    uint256 newValue (uint256 oldValue) {
    ghost_sumPendingShareMint = ghost_sumPendingShareMint + newValue - oldValue;
}
```

The ghost sums use `mathint`, mathematical integers without fixed-width overflow, so the bookkeeping does not introduce an additional overflow into the specification.

Withdrawal obligations require both a balance and a status. Settlement writes an epoch's remaining withdrawal amount before marking it claimable. The amount hook records the value, and the status hook adds it to the claimable-obligation sum when the epoch enters `CLAIMABLE`. Later claims reduce the sum as they reduce the remaining amount. Supporting invariants check that the ghost status and amount match contract storage.

Other sums reconcile user entries with aggregate epoch accounting:

```text
sum of user deposit entries
    = current OPEN epoch deposits + remaining closed-epoch deposit claims

sum of user withdrawal-share entries
    = current OPEN epoch withdrawal shares + remaining closed-epoch share burns
```

Separate coverage checks require Parent's YIELD balance to cover the withdrawal-entry sum. This is an inequality because unsolicited share transfers can make the actual escrow balance larger than the accounted obligations.

The share-supply invariant uses the pending-mint and pending-burn sums to establish the ledger relationship described in the Chimera section.

### State-Machine Properties & Induction

The state-machine specifications cover more than whether an enum contains an allowed value. They check that:

- Exactly the current epoch is open; future epochs remain untouched, and older epochs have the permitted historical statuses.
- Epoch transitions move forward, and original deposit/withdrawal totals remain frozen after closing.
- Remaining counters stay bounded and decrease during the appropriate phases.
- A persisted rebalance has a pending strategy, and a completed rebalance has none.
- Rebalance and executing-epoch states do not overlap.
- Lifecycle nonces remain positive, never decrease, and change only through their designated transitions.

An inductive invariant must be established initially and preserved by the methods included in the proof. The preservation step can begin from any state satisfying the assumed properties, including combinations that no real execution could reach unless those combinations are ruled out.

For example, opening the next epoch sets its status to `OPEN` without clearing its counters, because that epoch has never been used. During induction, the Prover could otherwise start with that future epoch already marked `CLAIMABLE` and containing nonzero remaining counters. Opening it would then appear to violate the invariant that open epochs have zero remaining counters. Supporting invariants rule out this impossible starting state. `requireInvariant` makes those dependencies explicit in the preservation checks.

Transition rules capture before/after relationships that a state predicate alone cannot express. The nonce rules call a symbolic production method and compare the resulting nonce with its prior value. Other rules restrict which methods may change it. Epoch transitions similarly permit only unchanged status or the documented forward transitions, including `NONE` to `OPEN` when a new epoch is created.

[ChildVault's invariant specification](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/vaults/ChildVault.invariants.spec) separately checks both handled-nonce domains. Epoch and rebalance commands cannot decrease their respective high-water marks, changing one domain leaves the other unchanged, and executing saved recovery does not consume a fresh nonce. Its backing invariant requires pending CCIP-send recovery to remain collateralized by USDC held on the Child.

### Performance-Fee High-Water-Mark Finding

Certora's monotonicity check found a rounding issue in the former performance-fee implementation. After minting fee shares, the code unconditionally replaced the high-water mark with the resulting settlement price. Fee shares rounded up and the price rounded down, so the new mark could be slightly below the previous one.

[Commit `86aea00`](https://github.com/contractlevel/yield-v2/commit/86aea00) changed the implementation to update the mark only when the new settlement price exceeded it:

```solidity
if (settlementPricePerShare > highWaterMark) {
    $.s_performanceFeeHighWaterMark = settlementPricePerShare;
}
```

The parametric rule compared the mark before and after a selected method call. Initialization needed a separate genesis condition: an arbitrary pre-initialization mark could otherwise make the initial assignment look like an invalid decrease. That modeling issue was separate from the rounding bug.

Performance fees were later removed. Charging both fee types cut too far into users' yield, and performance fees alone did not provide a viable business model for Yieldcoin. Management fees are simpler, more consistent, and easier to explain.

### Initialization & Reachable State

Several Parent properties use `getTreasury() != 0` to scope them to initialized operational state. The nonzero treasury is established during initialization and cannot subsequently be cleared through the supported setter.

The OpenZeppelin initialized-version flag was not a sufficient indicator for this model. The implementation constructor calls `_disableInitializers()`, which makes that flag nonzero even though Parent's operational initialization has not run. Proxy initialization is checked separately with the harness.

The treasury guard also needs care during induction. An unconstrained starting state could give an account the configuration role whilst the treasury and lifecycle nonces are still unset. Calling `setTreasury` could then make the guard true without initializing the nonces. That is not a reachable deployment sequence, but the guarded property alone does not exclude it.

The preservation blocks require initialized state before ordinary operational calls and treat initialization separately, starting from untouched epoch state and zero accounting. These genesis conditions describe the deployment state from which the operational properties must be established.

### External Calls, Libraries & Proof Boundaries

The configurations link tokens, adapters, registries, and routers to verification mocks. Dispatcher summaries resolve external calls to those modeled contracts.

The global Parent model uses a [deterministic adapter registry](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/harness/mocks/MockInvariantAdapterRegistry.sol) that returns the same modeled adapter for every protocol ID. Missing adapters, invalid adapters, and concrete local-strategy behavior are handled in separate function-specific configurations.

CCIP receipt has an explicit delivery assumption. A direct call to `ccipReceive` in CVL does not first perform the router's token transfer, so the backing proof requires the delivered assets to be present before processing the message. Authentication and payload checks are specified separately.

Linked public libraries were particularly difficult to diagnose. Some calls were unresolved and havoced (modeled with arbitrary return values and possible state changes). The [ParentVault harness](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/harness/vaults/ParentVaultHarness.sol) overrides affected functions to call the corresponding internal library implementation, including rebalance finalization. Those overrides must stay aligned with production code.

Some configurations also isolate expensive arithmetic. The [remote-deposit reconciliation specification](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/vaults/ParentVault.EpochDeposit.rules.spec) summarizes multiplication/division mathematically, asserting a positive denominator and a result that fits `uint256`. This verifies reconciliation assuming the helper's arithmetic contract, without reproving its assembly inside the larger check. The native implementation is exercised separately in the epoch-library specification and Foundry tests.

Some math-heavy rules retain numeric bounds, such as half of the maximum `uint256`. Others use a specific value when the amount is unrelated to the behavior being checked. The proportional withdrawal-claim rule also requires its intermediate multiplication to fit `uint256`.

Certora's global counter invariants are narrower than the Chimera checks. EPOCH-008 establishes that exhausting deposit claims leaves no shares waiting to be minted; it does not directly establish the reverse implication. EPOCH-013 checks that exhausting an initially nonzero withdrawal-share pool leaves no asset claims, excluding deposit-only epochs. These limits reflect difficulties modeling Solady's symbolic full-precision arithmetic. The stronger deposit-counter equivalence remains a Chimera assertion.

The [WorkflowRouter specification](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/modules/WorkflowRouter.spec) checks report validation, authorization, and configuration, but excludes successful dispatch and downstream call-failure paths because the low-level vault call was havoced. Those paths were left to [Foundry tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/unit/workflow-router/on-report/onReport.t.sol), rather than changing production code to accommodate the prover.

Arbitrary-method checks exclude implementation upgrades, whose effects depend on the replacement implementation. They also exclude external self-call helpers with arguments that only the vault constructs. Otherwise, the prover could combine a vault caller with attacker-selected internal parameters. The self-call boundaries are covered through function-specific checks using the appropriate inputs.

Results are conditional on the stated preconditions, linked models, method filters, and optimistic loop, recursion, fallback, and hashing settings in each configuration.

### Prover Budget & Verification Work

The monthly allowance at the time was 2,000 prover-minutes, and it was reached twice. During the second month, passing rules were not rerun unnecessarily; affected rules were rerun when their code or specification changed. Diagnosing library calls, splitting configurations, and reducing expensive combined checks mattered within that budget.

### Results at Audit Handoff

At audit handoff, Certora's configured rules and invariants were passing, and the Chimera runs reported no failures. At the [initial audit revision](https://github.com/contractlevel/yield-v2/commit/a08ecdf), the Certora suite contained 639 rule declarations and 35 invariant declarations across 21 specification files. Chimera contained 33 global property functions and 15 handlers, alongside the assertions within those handlers.

These counts include declarations once per file, excluding comments, imports, and `use rule` statements. They are source counts, not counts of individual prover jobs or distinct security requirements: configurations select which rules to run, and parametric rules can generate checks across multiple methods.

## AI Review & Findings

Security-focused AI reviews covered the whole repository and were run roughly weekly during v2 development. Tools used included:

- Cygent by Cyfrin
- Solidity-Auditor by Pashov
- Safestack AI
- Krait by Zealynx
- 0xsimao-ai by 0xsimao
- Audit-prep by CD Security
- Nemesis Auditor by Nikethan
- Plamen by Plamen Tsanev

Recon's Magic review was used once on v1, before the redesign discussed in Part I. The v2 reviews continued alongside the testing and formal verification work above.

Many of the Known Issues were flagged by these tools. Some depended on accepted parts of the system, such as trusting CRE-supplied TVL, and needed to be explicit in the Known Issues and Design Decisions documentation.

Cygent stood out for system-wide reasoning and feedback on documentation. 0xsimao-ai was particularly useful for accounting. Solidity-Auditor, Krait, Nemesis Auditor, and Plamen all flagged things worth documenting or addressing. Audit-prep helped direct the final cleanup and double checking.

### Settlement Guards & Forced Deposit Cancellation

Earlier settlement code used bootstrap pricing when TVL was zero, even if shares remained outstanding. That could let existing holders redeem against new deposits despite the previous position having no value. [Commit `cfa2d46`](https://github.com/contractlevel/yield-v2/commit/cfa2d46) changed settlement to revert in that case.

Nonzero TVL could also produce a price per share that rounded down to zero. [Commit `3534e75`](https://github.com/contractlevel/yield-v2/commit/3534e75) added an explicit rejection and a regression test for that case.

The donation finding described above had also led to a guard against allocating too few deposit shares. Cygent identified the resulting settlement problem: closing the epoch reverts, and although users can cancel their own deposits whilst it remains open, settlement could depend on their cooperation.

After researching the issue, I designed the forced-cancellation path added in [commit `fcfe3da`](https://github.com/contractlevel/yield-v2/commit/fcfe3da). A dedicated operator role can cancel a user's entire deposit and refund the USDC to that user. It is limited to the current open epoch; it does not cancel deposits after settlement has started.

### Inherited Token Initializer

Safestack AI identified two public `initialize` functions in YieldcoinShare whilst it inherited Chainlink's ACE ERC-3643 token. The inherited four-argument initializer remained callable alongside YieldcoinShare's own initializer.

[Commit `2a74163`](https://github.com/contractlevel/yield-v2/commit/2a74163) explicitly overrode the inherited initializer to revert, leaving the intended Yieldcoin initialization path. A regression test checked that the inherited selector was rejected. The ACE-based token implementation was later removed.

### Empty Credential Requirements

The inherited ACE credential validator accepted every account when no credential requirements were configured, and this behavior carried through to Yieldcoin's custom policy. [Commit `5d6545f`](https://github.com/contractlevel/yield-v2/commit/5d6545f) added an explicit rejection in the policy, including after all requirements had been removed. This policy was later removed with ACE.

### Recovery Funds & TVL

Cygent also helped with TVL reporting. One correction during this period was [commit `5efeca6`](https://github.com/contractlevel/yield-v2/commit/5efeca6): after withdrawing for a rebalance, the Child's active adapter was cleared. If the subsequent CCIP send failed, USDC remained in the Child as send recovery, but the no-active-adapter branch reported zero TVL. The fix included those retained rebalance funds and added a regression test.

### Double Division in Settlement

0xsimao-ai flagged a subtle maths issue with double division. Settlement first calculated a rounded price per share, then used it to calculate allocations. Flooring that intermediate price could over-allocate deposit shares or under-allocate withdrawal assets.

The [deposit correction](https://github.com/contractlevel/yield-v2/commit/e1bbc17) and subsequent [withdrawal correction](https://github.com/contractlevel/yield-v2/commit/98ce643) used the TVL/share ratios directly, avoiding the extra rounding step.

## Development Findings

Other issues were identified through deployment, review, and reasoning during development.

### Share & Asset Precision

The share-precision issue was found by deploying to testnets and checking how much YIELD a deposit minted. YIELD has 18 decimals and USDC has 6; the calculations had confused the token precisions with the conversion factor between them.

[Commit `777e5ce`](https://github.com/contractlevel/yield-v2/commit/777e5ce) corrected share precision to `1e18` and used asset precision for bootstrap pricing. The Parent was redeployed on testnet, and settlement, fee calculations, and tests were updated.

### Workflow Permissions

The WorkflowRouter authorizes the exact function selectors that can be called on a vault when a CRE report is submitted onchain.

Workflow selector permissions could survive a metadata update or removal and re-registration. [Commit `c28ee8a`](https://github.com/contractlevel/yield-v2/commit/c28ee8a) introduced selector generations: each successful metadata change advances the generation, making the previous permissions inactive. Selectors must then be explicitly authorized for the new configuration.

Metadata parsing was also hardened in [commit `f92ce9e`](https://github.com/contractlevel/yield-v2/commit/f92ce9e), requiring the exact 64-byte Keystone envelope before assembly decoding.

### Remote Deposit Completion

Remote net-deposit epochs originally became claimable when funds were sent, before the destination strategy deposit had completed. That also allowed later operations to proceed whilst settlement was still unfinished.

[Commit `b76d56d`](https://github.com/contractlevel/yield-v2/commit/b76d56d) kept these epochs `EXECUTING` and introduced `completeEpochDeposit`. Successful destination execution must be confirmed before the epoch becomes claimable.

### Binding Calls to Operations

An authorized lifecycle call also needs to identify which operation it is advancing. Without an expected nonce, a stale instruction could act on a later epoch or rebalance.

[Commit `d84d6d3`](https://github.com/contractlevel/yield-v2/commit/d84d6d3) added expected epoch and rebalance nonces to Parent lifecycle calls, with checks rejecting instructions for a different operation.

### Adapter Deposits & Rewards

Adapter checks were expanded to measure the position value credited by a deposit, rather than relying only on the requested amount or protocol return values. [Commit `fd6b9a7`](https://github.com/contractlevel/yield-v2/commit/fd6b9a7) added before/after TVL checks across adapters and validated compatibility between the market's asset and the vault's underlying asset.

Compound reward claiming also needed to handle tokens already held by the adapter. [Commit `166cb78`](https://github.com/contractlevel/yield-v2/commit/166cb78) added a sweep of that balance alongside newly claimed rewards. [Commit `3276d96`](https://github.com/contractlevel/yield-v2/commit/3276d96) then rejected reward-token configurations that would let the sweep include underlying principal or the Comet position token.

## CRE & Relay Testing

The offchain components were tested alongside the contracts. Regular Go fuzz campaigns supplemented the workflow's unit tests, and CRE CLI simulation was used to check trigger execution. The tests continued to evolve with the implementation, including after the Solidity audit.

### Workflow Tests

The [Go tests](https://github.com/contractlevel/yield-v2/tree/main/cre/workflow) cover configuration, pool selection, epoch accounting, report construction, and event handling. Handler tests supply controlled snapshots and events, then inspect which chain is targeted, what calldata is submitted, or why execution stops.

Examples include:

- Invalid configuration, duplicate chains, missing Parent configuration, and malformed contract addresses.
- APY thresholds, missing current-market data, invalid rates, and stale relay snapshots.
- Epoch mint/burn calculations, bootstrap pricing, minimum net withdrawals, overflow boundaries, and deposit reconciliation.
- Event source, nonce, and amount validation, plus pause and recovery guards.
- Report encoding, destination, observation timestamp, and submission errors.

The [accounting tests](https://github.com/contractlevel/yield-v2/blob/main/cre/workflow/internal/epoch/accounting_test.go) check the Go calculations against expected settlement results. Full-precision boundary cases include intermediate products larger than `uint256` whose final quotient still fits. A fuzz target checks that multiplication/division rounds down correctly and preserves its input values.

These tests use mocked capabilities, injected dependencies, and report recorders to isolate decisions and errors.

### Forks & CRE Simulation

The [fork-and-simulate script](https://github.com/contractlevel/yield-v2/blob/main/script/bash/fork-and-simulate.sh) starts five local Anvil mainnet forks, deploys the contracts, and generates a local CRE configuration using the deployed vault proxies and router addresses. It can then dry-run a selected workflow trigger through the CRE CLI.

This provided integration testing of trigger execution against locally deployed contracts and forked chain state.

### Relay Tests

The relay has [Rust tests](https://github.com/contractlevel/yield-v2/tree/main/services/relay/src) for configuration, provider responses, reserve identities, rate units, and Compound APY calculations. They check malformed responses, invalid rates, mismatched RPC envelopes, and incomplete ABI words.

[Runtime tests](https://github.com/contractlevel/yield-v2/blob/main/services/relay/test/runtime.test.cjs) run the compiled Worker in Miniflare with mocked upstream providers and local KV storage. They check authorization and routing, successful publication of all configured APYs, and preservation of the previous snapshot when a refresh fails through HTTP errors, redirects, oversized bodies, malformed data, or timeouts. Stale snapshots remain available from the relay so CRE can reject them using its freshness check.

## External Audit & Remediation

### Scope & Review Process

[Zealynx's audit](https://github.com/contractlevel/yield-v2/blob/main/audits/2026-09-zealynx-yieldcoin-v2.pdf) was a two-week review by Carlos Vendrell (Bloqarl), covering approximately 3,000 non-comment source lines of Solidity at [commit a08ecdf](https://github.com/contractlevel/yield-v2/commit/a08ecdf). The scope was `evm/src/`. The CRE workflow, the relay, deployment scripts, tests, and third-party dependencies were excluded, except where they affected the in-scope contracts.

Budget and the auditor's offering determined the scope. For the initial deployment using my own funds, the priority was the onchain contracts that hold assets and accept external transactions.

The repository was public, including the tests, formal verification specs, execution paths, Known Issues, and Design Decisions. A couple of extended screenshare calls walked through the codebase, rebalances, epochs, and supporting documentation with the auditor.

At the start of the engagement, I highlighted gaps in my knowledge and paths that could leave crosschain state stuck outside recovery as particularly valuable areas to investigate.

Findings were discussed and fixes submitted throughout the engagement. The auditor's tests were reproduced locally, regression tests were added, and all Foundry tests were rerun. Certora verification was deferred until the audit was complete, before deployment. The auditor retested the fixes and confirmed their status during remediation review.

The final report recorded 11 findings: one Critical, one High, six Medium, and three Low. Eight were fixed, two were mitigated with documented residual risks, and one was accepted as a known issue.

The audit was valuable in finding issues that the existing tests and verification had missed, particularly around external interactions. Working through those findings with the auditor strengthened the system before production.

### C-01: Receiver-unbound Child reports can drain a later active strategy

The Critical finding, C-01, was missing crosschain replay protection for CRE reports. I had assumed CRE's forwarder behaved like Chainlink's older Automation service, and that restricting calls to the configured forwarder was sufficient. Keystone allows anyone to submit a valid signed report, and the receiver address was not bound into the signature.

Chainlink documents this behavior in the [cross-chain replay section of its CRE security guidance](https://docs.chain.link/cre/guides/workflow/using-evm-client/onchain-write/building-consumer-contracts#cross-chain-replay), which recommends embedding and validating the target chain selector in the report payload.

The routers checked the forwarder, workflow identity, and allowed function selector. However, the same workflow was authorized across the Childs. A report intended for one Child could therefore be submitted to another Child's router without changing the signed report. Keystone tracked delivery separately for each receiver, so successful delivery to the intended router did not prevent submission elsewhere.

Operation nonces did not fully prevent this. A Child that had not participated in an earlier epoch could still accept that epoch's withdrawal nonce after becoming the active strategy. Replaying the old report there could withdraw and send funds to Parent, which would reject the message because the epoch had already settled. The funds would be stranded and require an upgrade to retrieve. Rebalance reports were also affected and could displace an entire strategy position.

The [fix](https://github.com/contractlevel/yield-v2/commit/14a57d6) bound the destination chain selector and router address into the signed report. WorkflowRouter checks both before forwarding the vault call. A valid report for one destination is now rejected at another. The same change added an observation timestamp and expiry, discussed with the stale-report finding below.

The original test and invariant scaffolding used an address created with `makeAddr` and pranked calls from that address to represent the forwarder. It checked receiver authorization without exercising Keystone's report-submission behavior. The [regression tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/receiver-domain-replay/receiverDomainReplay.t.sol) deploy KeystoneForwarder, configure signers, and submit signed withdrawal and rebalance reports to both intended and unintended receivers.

Where appropriate, new CRE integrations should include tests through KeystoneForwarder with signed reports, covering intended delivery, redirected reports, and retries after failure.

### H-01: A one-unit Aave v4 deposit permanently pins a remote epoch

The High finding, H-01, was another mistaken assumption about an external interaction. A positive deposit amount could round down to zero protocol shares, causing Aave v4 to revert. Dust amounts had not been adequately checked against the lending protocols.

The minimum user deposit did not prevent this. A deposit of 1 USDC offset against withdrawals worth 0.999999 USDC leaves a net deposit of one USDC base unit. With a remote strategy, Parent could close the epoch and bridge that amount before the Child attempted to supply it.

Aave's rejection would then leave the Child in `EPOCH_DEPOSIT` recovery, with Parent's epoch still `EXECUTING`. Recovery retried the same amount, which would still convert to zero shares. Waiting for yield to accrue would not fix the conversion. The pending epoch would block later settlement and rebalances.

The [fix](https://github.com/contractlevel/yield-v2/commit/e7e38a6) added dust handling to the Aave v3 and v4 adapters. Deposits too small to represent a protocol position are retained as explicitly tracked adapter assets, capped at 50 USDC base units (0.00005 USDC). They remain included in TVL and available for withdrawal. A later deposit combines with the buffer and supplies it once the amount is representable.

This lets the Child accept and account for the dust without leaving the crosschain operation stuck. Rejecting the deposit at that point would not undo Parent's earlier transaction or the transfer that had already arrived.

The custom lending mocks had not reproduced this rejection. The fix updated the mocks and added [fork tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/fork/security/aave-dust/aaveDust.t.sol) against Aave, checking dust buffering and subsequent supply, including after exchange-rate increases. [Integration tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/aave-dust/aaveDust.t.sol) check that the Child avoids recovery and later supplies the buffered amount. Separate [Compound fork tests](https://github.com/contractlevel/yield-v2/commit/43e63ee) checked its zero-principal-rounding behavior.

### M-01: Failed close-report retries let late depositors capture incumbent yield

M-01 concerned retrying a failed epoch-close report after its TVL snapshot had become stale. Settlement trusted the TVL read and reported by the CRE workflow, but signed reports had no expiry.

A depositor could make an epoch eligible for closing, then cancel the only deposit after the CRE workflow had generated the signed report but before the close transaction executed. This required winning a timing race during report generation and delivery. Closing the now-empty epoch would revert, leaving a signed report that Keystone allowed anyone to retry. The epoch nonce remained unchanged.

If the epoch stayed empty, later scheduled closes would skip it while the strategy continued generating yield. The attacker could then deposit again and resubmit the old signed report before a fresh close succeeded. Its epoch nonce still matched, but its TVL omitted the yield accrued since the observation. The attacker would receive too many shares, capturing yield belonging to existing holders.

The [fix](https://github.com/contractlevel/yield-v2/commit/14a57d6), shared with C-01, added a signed observation timestamp and a 30-minute freshness limit. WorkflowRouter rejects future-dated or expired reports before forwarding any vault call. Failed deliveries can still be retried within that window; older reports require a fresh observation and report.

The [regression tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/stale-report-retry/staleReportRetry.t.sol) use KeystoneForwarder and signed reports to reproduce the failed-close sequence. They check that an expired retry cannot settle the epoch and that a fresh report prices the later deposit using the updated TVL.

### M-02: Adapter donation recovery lets an unseeded bootstrapper steal depositor principal

Without a permanent seed, the first depositor could acquire the entire initial share supply and withdraw almost all of it, leaving very few share units outstanding. Supplying directly to Aave on behalf of the adapter could then make each remaining share unit represent substantial value.

Deposit claims round down, with the final claimant receiving the remainder. An attacker could use permissionless claims to make other depositors claim first and collect the accumulated rounding remainder themselves. By offsetting deposits and withdrawals in a zero-net-flow epoch, they could also recover the value supplied directly to Aave. Together, these steps could transfer later depositors' principal to the attacker.

The design [already included](https://github.com/contractlevel/yield-v2/blob/a08ecdfdb5aa603366ac9a342791cc532052ee52/evm/src/vaults/ParentVault.sol#L380-L381) a permanent seed position. Initially seeded YIELD shares are locked with no withdrawal functions. The audit [clarified the intended deployment procedure in the documentation](https://github.com/contractlevel/yield-v2/commit/259528f): deposit at least 100 USDC, settle and claim the seed shares, transfer them to the permanent lock, and verify the locked balance before normal operation.

The finding was classified as mitigated with no changes to the code. The bootstrap procedure establishes the seed, but the vault does not enforce it onchain.

### M-03: Outbound CCIP recovery is reported as backing while committed to a settled epoch

This was a valuable finding in a niche execution path. If a Child withdrew assets for an epoch but the outbound CCIP send failed, the assets remained on the Child in `CCIP_SEND` recovery. Its TVL calculation included those assets even though they were reserved for the epoch's withdrawing users.

For example, if half the shares backed by 1,000 USDC were allocated a 500 USDC withdrawal, a failed send left 500 USDC in the strategy and 500 USDC in recovery. The Child reported 1,000 USDC of TVL, overstating the backing for the remaining shares by 500 USDC.

The CRE workflow would normally block further settlement during recovery, reducing operational exposure. The reported TVL was still incorrect, and observations across the Parent and Child chains were not atomic.

The [fix](https://github.com/contractlevel/yield-v2/commit/79b5662) excludes epoch-withdrawal send recovery from TVL. Rebalance-send recovery remains included because those funds still back the share supply while moving between strategies.

[Regression tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/recovery/ccip-send/ccipSend.t.sol) check both cases, including the withdrawal-recovery TVL as the next epoch reaches its minimum age. The Chimera TVL property was also updated to distinguish the two recovery types.

### M-04: Over-capacity CCIP transfer is stored as replayable recovery, permanently locking every holder's principal

CCIP's rate limiter distinguishes between a temporarily depleted allowance and a transfer larger than the configured capacity. The first can succeed after the allowance refills. The second cannot succeed against the same capacity, regardless of how long it waits.

ChildVault previously caught both failures and stored `CCIP_SEND` recovery. If an epoch withdrawal or rebalance exceeded the capacity, recovery would keep retrying the same amount. Normal operations remained blocked while that recovery was pending.

The [fix](https://github.com/contractlevel/yield-v2/commit/65d4776) rethrows `TokenMaxCapacityExceeded`, rolling back the Child transaction instead of storing send recovery. Temporary `TokenRateLimitReached` failures still enter recovery. [Regression tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/ccip-rate-limit-capacity/ccipRateLimitCapacity.t.sol) use CCIP's rate-limiter library to exercise both cases, checking rollback of the Child's withdrawal and nonce changes for the capacity error and preservation of the intended payload for temporary exhaustion.

At the time of writing, the relevant token-pool rate limits are disabled. The pool owner or designated rate-limit administrator can change that configuration, including increasing capacity or disabling a limit. The original recovery approach could therefore have succeeded after an external configuration change, even though waiting for a refill alone would not help.

The change rolls back the Child transaction, but Parent remains pending. If external capacity cannot be changed, there is no established recovery procedure and an upgrade may be required. This needs further review before capacity limits become a realistic operational constraint. See [KI-031](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-031--ccip-capacity-errors-can-leave-parent-waiting-without-child-recovery).

### M-05: Base-unit withdrawals exhaust Child LINK and pin global settlement

This was the most architecturally significant finding and the hardest to address. Yieldcoin deliberately subsidizes CCIP fees, so the question was how to prevent uneconomic withdrawals from exhausting those funds without making settlement awkward for users.

Deposits had a one-USDC minimum. Withdrawal intents were submitted in shares, whose exact USDC value was not known until settlement, so they required only a nonzero share amount. A holder could split a small position into withdrawals worth one USDC base unit each. Each remote withdrawal epoch could consume a full CCIP fee from the Child's LINK balance, despite returning almost no value. Once LINK was exhausted, a failed send would leave the Child in recovery and block further settlement until it was funded and recovery succeeded.

The [first remediation](https://github.com/contractlevel/yield-v2/commit/959087c) combined a one-USDC remote-withdrawal settlement charge with forfeiture of remote net withdrawals at or below one USDC. In the forfeiture case, the epoch settled without a crosschain withdrawal: users could claim the deposits already held on Parent, but the remaining withdrawal value stayed in the remote strategy.

The charge was [removed](https://github.com/contractlevel/yield-v2/commit/93c3582) because the resulting user experience was poor. The forfeiture threshold was then [reduced to below 0.01 USDC](https://github.com/contractlevel/yield-v2/commit/9612c5c), before forfeiture was replaced entirely by settlement deferral. Subsidizing protocol operation remained an intentional design decision.

The [final approach](https://github.com/contractlevel/yield-v2/commit/4864ee0) defers settlement when an epoch's remote net withdrawal is below one USDC. `closeEpoch` reverts atomically, leaving the epoch `OPEN` and its intents unchanged. No Child withdrawal or CCIP send occurs. The CRE workflow checks the estimated net flow before submitting the close; the contract enforces the threshold independently. Zero-net-flow epochs can still settle without bridging.

This preserves withdrawal value, but introduces an availability tradeoff. An epoch can remain open until further activity or cancellation moves its net flow out of the subminimum range, even when individual requests are large. Serviced transfers still consume subsidized LINK and require monitoring and replenishment. These residuals are documented in [KI-028](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-028--subminimum-remote-net-withdrawals-defer-epoch-settlement) and [KI-029](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-029--subsidized-remote-flows-can-exhaust-link-and-delay-epoch-settlement); the report classified the finding as mitigated.

[Close-epoch tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/unit/parent-vault/close-epoch/closeEpoch.t.sol) and integration tests were updated alongside the Chimera handlers to check the threshold and unchanged state when settlement is deferred.

### M-06: CCIP token-pool fee updates silently undercollateralize remote-deposit shares

The audit highlighted a CCIP behavior I was unaware of: token-pool configuration can allow fees to be deducted from the transferred assets, so a successful send does not necessarily deliver the full amount. These are separate from the CCIP fees paid in LINK.

Parent allocated deposit shares at epoch close using the expected net deposit. The Child could receive and successfully deposit a smaller amount, yet Parent's completion call would still make the original share allocation claimable. No recovery was triggered because the transfer and destination deposit had succeeded. The resulting shortfall would dilute existing holders.

The [fix](https://github.com/contractlevel/yield-v2/commit/2136cc1) added `actualDepositAmount` to `completeEpochDeposit`. The CRE workflow supplies the amount from the Child's deposit-success event. Parent rejects zero or more than the expected net deposit. For a shortfall, it reduces the epoch's pending share allocation and authoritative share supply before making the epoch claimable.

The reduction uses total epoch deposits minus the delivery shortfall, so the epoch's depositors bear that shortfall. For example, with no offsetting withdrawals, a 100 USDC deposit delivering 99 USDC receives shares for 99 USDC. Completion reverts if the adjusted allocation rounds to zero, an extreme edge case documented in [KI-026](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-026--extreme-remote-deposit-reconciliation-can-remain-executing-when-adjusted-shares-round-to-zero) and not expected in normal operation with the deployment procedure’s 100 USDC seed lock.

[Integration tests](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/ccip-deposit-reconciliation/ccipDepositReconciliation.t.sol) check reconciliation using the amount emitted by the Child. A separate [CCIP pool test](https://github.com/contractlevel/yield-v2/blob/main/evm/test/integration/security/ccip-deposit-reconciliation/realCcipPoolDepositReconciliation.t.sol) enables a transfer fee on a real pool implementation and checks the resulting share allocation against the amount released at the destination.

### L-01: ParentVault beneficiary erases withdrawals and strands all redeemed assets

`depositFor` and `withdrawFor` accepted ParentVault itself as the beneficiary. Claiming such a withdrawal would burn the escrowed shares and transfer USDC from the vault to itself, consuming the claim while leaving the assets stranded. A deposit could similarly mint shares to the vault, which had no path to withdraw them.

The [fix](https://github.com/contractlevel/yield-v2/commit/750a58b) rejects ParentVault as the beneficiary in both functions, with unit tests for each rejection. This is a convenience guard against one invalid destination; it does not validate whether an arbitrary beneficiary can recover its position.

### L-02: Inactive Aave target supply can self-seal a full rebalance recovery

Permissionless third-party supplies were documented in [KI-008](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-008--strategy-tvl-can-include-permissionless-third-party-supplies). This finding examined their interaction with Aave supply caps and rebalance recovery.

An attacker could supply assets on behalf of an inactive destination adapter, consuming capacity needed for a rebalance. If the subsequent rebalance deposit failed against the supply cap, the Child would retain the withdrawn funds in `REBALANCE_DEPOSIT` recovery and retry the same amount.

Recovery preserves the assets, but cannot withdraw the unsolicited position to release capacity. If that position plus the pending deposit exceeds the reserve cap, unrelated suppliers withdrawing cannot resolve the condition. Progress would require a cap increase or an upgrade to reconcile the pending operation.

The specific scenario was [documented as KI-027](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-027--aave-supply-caps-can-leave-rebalance-or-epoch-deposits-in-recovery), within the accepted threat model of recovery waiting on external conditions. At the reviewed scale, an attacker would have to give up substantially more capital than the value immobilized. That assessment depends on live reserve headroom relative to Yieldcoin's position and needs revisiting as either changes. The finding was acknowledged without a contract change.

### L-03: Report-driven completion of a Parent-local rebalance target can lock backing in transit

A rebalance targeting Parent completes when its CCIP transfer arrives. A caller with the rebalance-operator role could call `completeRebalance` before arrival, finalizing the strategy prematurely and causing the incoming transfer to be rejected. This requires privileged access within the system's acknowledged role trust model.

The [fix](https://github.com/contractlevel/yield-v2/commit/8ecd597) rejects report-driven completion when the pending strategy is on Parent. This was a useful, simple invariant check, retained as defense in depth.

### Audit Reflections

An independent review was essential preparation for deployment. The findings improved both the implementation and the understanding of its remaining limitations. Zealynx also published [a case study of the engagement](https://www.zealynx.io/case-studies/yieldcoin-crosschain-vault-recovery), explaining the findings from the auditor's perspective.

## Post-Audit Changes & Verification

Before deployment, the [Certora suite was reconciled with the audit changes](https://github.com/contractlevel/yield-v2/commit/3f2afdd). Specifications were updated to reflect the revised contract behavior. All configured Certora rules and invariants passed before deployment.

### Deposit Allowlist

A small [allowlist module](https://github.com/contractlevel/yield-v2/blob/main/evm/src/modules/Allowlist.sol) was added before deployment to restrict deposit access. The intention is to operate with my own funds initially, potentially admit a few early users, and decide how best to open access more broadly. For this purpose, a simple address list provides the deposit restriction previously handled through ACE.

When enforcement is enabled, `deposit` requires the caller to be allowlisted, and `depositFor` checks both the caller and beneficiary. The allowlist operator can update membership or disable enforcement. Membership is not required for withdrawals, claims, or cancellations, so removing an address does not prevent it from exiting.

The [allowlist verification work](https://github.com/contractlevel/yield-v2/commit/1206dd2) included a dedicated [Certora specification](https://github.com/contractlevel/yield-v2/blob/main/evm/certora/spec/modules/Allowlist.spec) for configuration permissions, membership updates, and validation with enforcement enabled or disabled. ParentVault rules check rejection of deposits from unlisted callers and, for `depositFor`, unlisted beneficiaries. Unit and integration tests accompanied the specifications.

The allowlist delta was formally verified before deployment, but was outside the external audit.

### Property Workflow

After deployment, I ran a property workflow I had started building to automate my approach to understanding contracts and developing their security properties. The workflow builds a system model from source and documentation, supported by Foundry and Slither extraction. It traces assets, obligations, state transitions, failure paths, and trust assumptions.

The modelling identified an inconsistency between two paths that complete a rebalance on Parent. The vault already has its own chain selector in the immutable `i_thisChainSelector`, which the immediate-success path uses. If the deposit fails and later succeeds through [executeRecovery](https://github.com/contractlevel/yield-v2/blob/14da24911425adf0ee8bddc010afcb26291e7629/evm/src/vaults/ParentVault.sol#L579), finalization instead copies `pendingStrategy` from storage, including its chain selector.

During normal operation, the chain selector stored in state matches the immutable.

The issue was confirmed from the system model before property discovery ran; no generated test or formal proof was involved.

The planned correction is to finalize Parent recovery with the pending protocol and Parent's own immutable chain selector, matching the immediate-success path. It is documented in [KI-030](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md#ki-030--parentvault-rebalance-recovery-finalizes-the-pending-strategy-not-the-chain-that-received-the-funds) and deferred to a future upgrade.

## Roles, Timelock & Operational Authority

### Administration & Upgrades

Each chain has an OpenZeppelin TimelockController with a three-day minimum delay. It holds `DEFAULT_ADMIN_ROLE` for the local vault, workflow router, and adapter registry, plus the share token on Parent. It also holds `UPGRADER_ROLE` for the vault and share-token proxies. The [role assignments](https://github.com/contractlevel/yield-v2/blob/main/docs/protocol/ROLES.md) document the current configuration.

The administration multisig proposes, executes, and can cancel timelock operations. A separate canceller can also cancel scheduled operations. The delay primarily protects role administration and upgrades, providing time to review and cancel a proposed change before execution.

### Operational Roles

Operational roles act without the three-day delay:

| Authority                     | Purpose                                                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration operator        | Configure counterpart vaults, CCIP gas limits, adapters, supported protocols, treasury, and workflow permissions.                                 |
| Pauser / unpauser             | Stop contract operations and deliberately resume them. Dedicated emergency pausers can pause vaults and routers without having unpause authority. |
| Allowlist operator            | Manage deposit access and enable or disable enforcement.                                                                                          |
| Deposit-cancellation operator | Refund a user's deposit in the current open epoch, including while paused.                                                                        |
| LINK / rewards operators      | Withdraw vault LINK and use supported reward-claiming functions.                                                                                  |
| WorkflowRouter                | Call the vault's epoch and rebalance functions through validated workflow reports.                                                                |

ParentVault holds the share token's mint and burn roles. Recovery execution is permissionless, with its inputs fixed by stored state.

The immediate operational assignments favor convenience while the protocol is being used privately. Configuration has needed changing several times. These remain trusted powers: the upgrade delay does not delay changes made through existing operational roles. A compromised configuration operator could redirect funds through malicious counterpart vaults or adapters. A dedicated emergency pauser would remain even if configuration authority moved to a multisig.

### CRE Workflow Ownership

The CRE workflow has a dedicated owner multisig, separate from the multisig administering protocol upgrades. Workflow management is not behind the protocol's three-day timelocks.

The onchain registry requires a linked workflow-owner address. That owner controls the workflow supplying trusted TVL and privileged instructions. Retaining management access allows the workflow to be maintained, while continued operation also depends on CRE service access and funding. Giving up that control would not remove the external service dependency.

Chainlink's [documented multisig linking flow](https://docs.chain.link/cre/guides/operations/linking-wallet-keys#using-multi-sig-wallets) requires a signer's private key in the CRE CLI's local `.env` for signature generation. Unsigned transaction data is then submitted through the multisig for approval and execution.

## Remaining Assumptions

Settlement relies on the CRE workflow reporting accurate TVL, destination amounts, and successful remote operations. The contracts validate report authorization, destination, freshness, and operation identity; the workflow remains responsible for the observations it supplies.

Strategy assets remain exposed to lending-market losses and withdrawal liquidity, USDC issuer controls, and CCIP delivery. Recovery retains failed operations for retry, but settlement can remain blocked while external conditions prevent completion. Some cases require administrative intervention or an upgrade.

The [Known Issues](https://github.com/contractlevel/yield-v2/blob/main/docs/security/KNOWN_ISSUES.md) document these dependencies and accepted limitations. They need reviewing as TVL, supported markets, external configurations, and access to the protocol change.

---

# Part IV: Production Operations

Yieldcoin went live on 14 October 2026, operating with my own funds. This section covers launch through 3 December 2026, including the operational problems, interventions, and workflow changes during that period.

## Deployment & Launch

Before activating the CRE workflow, deployed contracts, configuration, roles, and funding were checked through block explorers, with an agent helping confirm the setup. The [deployment addresses](https://github.com/contractlevel/yield-v2/blob/main/docs/protocol/NETWORKS.md) link to the contracts on each chain.

The initial strategy was Aave v3 on Base. A 150 USDC deposit was settled through the [first epoch](https://basescan.org/tx/0xbda323797dc5800af3d42c8dda9e9320f5610316f3ac0ffa48b8a7ad465beadb), then its shares were claimed and [100 YIELD transferred to a dedicated seed lock contract](https://basescan.org/tx/0xe85788099afc47b812e98c2dba43cf2d86240533b293e9289b85b59bc0cb72e6).

Monitoring used the [protocol dashboard](https://yield.contractlevel.com/monitor), the CRE UI, and agent-assisted checks of transactions and crosschain state. When an operation stopped progressing, these were used to identify where execution had stopped and confirm the result of manual intervention.

## Initial Management-Fee Offset

The management-fee clock started when ParentVault was initialized, several weeks before the CRE workflow went live. The first rebalance therefore collected fees for that inactive period as well as the time the protocol had been operating.

On 16 October, an [offset script](https://github.com/contractlevel/yield-v2/commit/61f9c77) compensated for the full first management-fee issuance, rather than attempting to isolate only the inactive-period portion. The amount was rounded up to 103,793 USDC base units (0.103793 USDC).

The USDC was [supplied directly to Aave v3 on Ethereum on behalf of the active adapter](https://etherscan.io/tx/0x602fff4f0e22d2df61c6f47b369ad2c4ae152f9e8063043edf5dc64a345af679). This increased the backing without minting additional YIELD, offsetting the dilution from the first fee.

## APY Observation Timing

The daily rebalance check initially ran at midnight UTC. The first rate spike led Yieldcoin into Ethereum Aave v3, and the next two midnight checks kept it there because it was still selected as optimal. The observations coincided with temporary spikes in the USDC supply rate:

| Date       | Midnight base APY | Approximately 12 hours later |
| ---------- | ----------------: | ---------------------------: |
| 15 October |          13.4964% |                      4.1351% |
| 16 October |          12.3644% |                      3.8316% |
| 17 October |          12.5014% |                      3.8469% |

Historical Aave rate reads and account activity explained the pattern. A [large account](https://etherscan.io/address/0x56957e411ea83a0b4a0689c1fb0d1e5ea0d20149) repeatedly withdrew roughly 134 million USDC shortly before midnight and supplied it again shortly afterward. The temporary reduction in supplied liquidity increased utilization and the supply rate. The rate dropped when the liquidity returned, roughly ten minutes after the midnight rebalance check; the lower rates in the table were measured about twelve hours later. The activity explains the rate spikes, but does not establish the account holder's intent.

The [rebalance observation was moved to 18:00 UTC](https://github.com/contractlevel/yield-v2/commit/47ad9c0), with relay refreshes at 17:50, 17:55, and 17:58. The first observation at the new time, on 17 October, saw Ethereum Aave v3 at approximately 3.8412%, outside the temporary spike, and prompted the Aave-to-Compound rebalance discussed below.

Rescheduling removed this timing coincidence. Strategy selection still compares rates at the observation time; it does not average them over a longer period.

## Event and State Timing

### Rebalance Continuation — 17 October

On 17 October, Parent initiated rebalance nonce 2 from Aave v3 to Compound v3 on Ethereum. The finalized `RebalanceInitiated` event triggered the CRE workflow, but its separate Parent-state read returned values consistent with the state before that transaction. The CRE workflow's handler for that trigger expected `REBALANCING`, classified the event as stale, and returned without calling the Ethereum Child.

Parent remained `REBALANCING`, blocking further settlement and rebalances. The strategy change itself was local to Ethereum, but still needed the workflow to continue the operation initiated on Base. No Child recovery state existed because the Child call had not happened.

A [recovery script](https://github.com/contractlevel/yield-v2/blob/main/evm/script/interactions/RetryEthereumMainnetRebalance.s.sol) checked the chain, administrator, and Child's last handled rebalance nonce. It temporarily granted the rebalance-operator role, [executed nonce 2](https://etherscan.io/tx/0xf3a08e4380d1355e4bf1d4b793669921b775c5550fc37fa20fbca3d7724407c5), and [revoked the role](https://etherscan.io/tx/0x938ae4dc4e4b653d1858679c5c0789ad7ec74483d3e33a7de55ccddb23716755).

The [workflow fix](https://github.com/contractlevel/yield-v2/commit/5cb269d) allowed a valid event to continue when the separate state read still reflected the pre-event state. The rebalance nonce still had to match. When the read showed `REBALANCING`, the pending destination also had to match the event. Tests were updated for both observations.

The corrected workflow was redeployed, its identity authorized across the six routers, and the previous identity retired. This incident exposed an assumption in the handler: a finalized event and a separately requested finalized state were not necessarily observations of the same point in chain history.

### Epoch 3 — 28 October

The same assumption affected withdrawal settlement on 28 October. Parent closed epoch 3 and emitted `EpochWithdrawExecuting`, but the workflow's separate state read showed the epoch as `OPEN`, consistent with pre-event state. The handler returned `stale epoch event` without calling the Avalanche Child, leaving Parent's epoch `EXECUTING`.

By this point, administrative authority had been handed to the timelocks. Manual continuation required scheduling a temporary epoch-operator role grant on Avalanche and waiting at least three days before execution. After the grant was executed, the [manual withdrawal](https://snowtrace.io/tx/0x9c62af607a241a98200dc8a25570ac78de6e5e94c07950693ed838a25968fa54) sent 5.009691 USDC to Base, where the [epoch settled](https://basescan.org/tx/0x14c966c61aa22030f3e9973b9a5dc6fe8ed910514af66b15215a91bc9b566773). The temporary role was then renounced. Renouncing the role directly avoided another timelocked operation to revoke it.

### Epoch 4 — 1 November

The first correction allowed the pre-event lifecycle state, but still compared the event's withdrawal amount against accounting fields populated by the closing transaction. On 1 November, that comparison returned `epoch withdrawal amount mismatch`, leaving epoch 4 `EXECUTING`.

A second timelocked role grant allowed the [manual withdrawal of 2.005491 USDC](https://snowtrace.io/tx/0xf6a050615c52ae7f58bac40df85795abf41642026f36558e24971ae030eaae7e) on 5 November. The transfer [settled on Base](https://basescan.org/tx/0x1a168c7aeea6ceea28b779a9edadb03b0de5aee6782fa74609c6c99f6dc88884), and the temporary role was renounced.

The [final fix for epoch withdrawal continuations](https://github.com/contractlevel/yield-v2/commit/d3f5903) distinguishes the two observations. For pre-event state, it uses the positive withdrawal amount from the authenticated finalized event. For post-event state, it also compares that amount with the settled accounting. Event handlers can process continuations despite a recovery flag in their separate snapshot, while pause checks remain enforced. Scheduled operations still stop during recovery. Tests were updated for these cases, and the workflow was redeployed.

| Epoch | Incident to settlement      | CCIP send to Base settlement |
| ----- | --------------------------- | ---------------------------- |
| 3     | 3 days, 8 hours, 21 minutes | 14 seconds                   |
| 4     | 4 days, 28 minutes          | 22 seconds                   |

Both delays included time before scheduling and after the three-day minimum expired. The incidents delayed claimability and blocked subsequent epoch settlement and rebalances, but caused no recorded loss of principal. Once the manual withdrawals were sent, CCIP completed promptly. The contracts did not need upgrading.

PLACE PRODUCTION TIMELINE DIAGRAM HERE

## Workflow Redeployment

Each replacement required coordination between the CRE registry and the six onchain WorkflowRouters:

1. Pause the active workflow through its owner Safe.
2. Build and upload the replacement artifact, then execute the unsigned registry transaction through the Safe.
3. Update the workflow ID in configuration and documentation.
4. Fund the configuration operator on each chain and [configure the routers](https://github.com/contractlevel/yield-v2/blob/main/evm/script/interactions/ConfigureWorkflowRouter.s.sol) with the new workflow's metadata and permitted function selectors. Retire the previous workflow ID on every router.
5. Check registry status, router permissions, vault pause/recovery state, and any temporary-role revocations.
6. Activate the replacement through the Safe and confirm its registry status.

Router configuration was checked separately on every chain. On Polygon, an old-workflow retirement transaction ran out of gas after the new workflow had been configured, requiring a retry with a higher gas limit. Unused native funds were returned after configuration.

The CRE UI/API sometimes lagged the registry after Safe transactions. Direct onchain reads were used to confirm deployment and activation rather than relying on the displayed status alone.

By the cutoff, rebalance checks ran daily at 18:00 UTC and epoch settlement ran weekly on Sunday at 12:00 UTC. Settlement moved from Wednesday to Sunday during workflow redeployment, which is why epochs 3 and 4 closed four days apart.

## Production Returns & Costs

As of 3 December, five epochs had settled, epoch 6 was open, and 18 rebalances had completed, with none in progress. No further intervention was needed after 5 November through the cutoff.

Of the 18 rebalances, 15 moved funds across chains and 3 changed protocols on the same chain. Repeated switches included Compound v3 on Optimism and Aave v3 on Avalanche. The 19 CCIP messages comprised 15 rebalances, one epoch net deposit, and three epoch net withdrawals.

### Performance

Over the first 50 days of operation, the net total return was 0.72%, equivalent to a compounded annualized return of 5.37%. The dashboard measures the change in value per economic share since the first settled epoch, accounting for collected and accrued management fees. Direct supplies that increase backing, including the first-fee offset, are included in the return.

Yieldcoin's net return exceeded the passive return of 11 of the 12 integrated markets over this period. The passive-market returns show what leaving USDC in each market would have earned over the same period. They exclude incentive rewards and transaction costs. Yieldcoin’s figure excludes protocol-subsidized operating costs.

| Market              | Chain          | Total return |
| ------------------- | -------------- | ------------ |
| Compound v3         | Optimism       | 0.909%       |
| **Yieldcoin (net)** | **Crosschain** | **0.723%**   |
| Aave v3             | Avalanche      | 0.693%       |
| Aave v3             | Optimism       | 0.666%       |
| Aave v3             | Base           | 0.660%       |
| Compound v3         | Base           | 0.629%       |
| Aave v4             | Ethereum       | 0.603%       |
| Aave v3             | Ethereum       | 0.545%       |
| Compound v3         | Ethereum       | 0.539%       |
| Aave v3             | Arbitrum       | 0.515%       |
| Aave v3             | Polygon        | 0.471%       |
| Aave v4             | Avalanche      | 0.422%       |
| Compound v3         | Arbitrum       | 0.422%       |

#### Benchmark Methodology

The comparison runs from 14 October 2026 at 12:00:27 UTC to 3 December at 19:06:21 UTC: 50.295764 days.

- **Aave v3:** growth in the supply index, checked against `getReserveNormalizedIncome` at both endpoints.
- **Compound v3:** growth in the supply index, including interest since `lastAccrualTime`. Utilization and accrued supply were checked against `getUtilization` and `totalSupply`.
- **Aave v4:** growth in the asset value of a fixed quantity of Hub supply shares, using `previewRemoveByShares`. The underlying asset, Hub, and asset ID were checked through the Spoke reserve.

Yieldcoin's net return was independently reconstructed from Parent's share accounting and the active strategy's value, including collected and accrued management fees and the disclosed offset.

| Chain     | Start block | End block |
| --------- | ----------- | --------- |
| Base      | 52594940    | 65672031  |
| Ethereum  | 26190599    | 26551599  |
| Arbitrum  | 514733205   | 529862680 |
| Avalanche | 97526970    | 102115255 |
| Optimism  | 158190225   | 160363002 |
| Polygon   | 95515938    | 98412861  |

Aave v3 and Compound indices were accrued to the common timestamps. Aave v4 used the nearest preceding blocks, within 10 seconds of the target timestamps.

### Costs

CCIP fees across the 19 identified messages totaled approximately 0.615135 LINK. The [monitoring dashboard](https://yield.contractlevel.com/monitor) discovers messages through the CCIP API and checks fees against transaction receipts and vault LINK transfers. All 19 source receipts were also checked directly.

Annualizing approximately 0.615135 LINK over the observation period gives 4.46 LINK per year, or roughly $45 at an assumed $10 per LINK. These fees are subsidized by the protocol and accounted for separately from holder returns. Transaction gas and operator time are separate costs. CRE costs are undisclosed.

---

# Part V: Lessons & Reflections

Yieldcoin has taken over a year of full-time work. I’m happy that the technical vision has been realised, particularly the crosschain state machine, and remain bullish on stablecoins, onchain finance, and the Chainlink technology it uses. For me, Yieldcoin is the ideal DeFi protocol: it has a clear purpose, an understandable source of yield, and uses established infrastructure. The result is a live, automated financial protocol that won a major hackathon and has been independently audited.

## Technical Lessons

### Crosschain Architecture & Recovery

Crosschain race conditions were the biggest technical lesson. I wanted users to deposit and withdraw on every chain, but the protocol didn’t need to treat all chains the same from the user’s perspective. Having users interact with one chain wasn’t that big a deal. The other chains became backends.

Moving from per-user operations to protocol-level operations made a lot of sense. It became much easier to reason about what could fail and how the system would recover.

Mapping every transition, exactly where it could go wrong, and how state would progress out of failure was the first thing I got right about v2.

### External Interactions

The biggest lesson from the audit was to be more defensive and paranoid about external interactions. The Critical and High findings came from assumptions about how the CRE forwarder and lending protocols behaved. The mocks used in the test and invariant suites reflected those same assumptions.

In future, I’d spend more time checking the dependencies themselves, especially their failure conditions and behavior at boundary values.

### Operational Permissions

CCIP gas-limit configuration and crosschain vault configuration currently share a role. After operating the system, I’d separate them. Gas limits are less security-critical and more convenient to adjust through an operational EOA, while changes to crosschain senders and receivers should be controlled by a multisig.

For the private launch, I’d also have delayed the timelock handoff until the intended execution paths had been exercised in production. It would have saved time and effort during the early interventions. That would also have meant retaining immediate administrative authority for longer.

### Documentation Review

I’d dedicate significantly more time to reviewing the docs before audit. With multiple agents contributing edits, it was easy to skim changes and let minor inconsistencies slip through.

### Working With New Technology

Yieldcoin was the first thing I built with CRE, and I wasn’t as familiar with Go as Solidity. Building the workflow meant learning both while working around CRE’s service quotas, including EVM reads and writes per execution, trigger counts, and response sizes. It was also an opportunity to use Go’s fuzzing support for the financial calculations. In future, I’d consider separate contracts containing only getters that aggregate reads from a project’s contracts and external protocols on the same chain.

Chimera was new to me too. It was an opportunity to learn the framework and run the same invariant suite through Foundry, Medusa, and Recon-fuzzer.

Contract-level compliance has interested me since the first project built under Contract Level. With [ACE](https://github.com/smartcontractkit/chainlink-ace), I built custom extractors and policies, submitted pull requests, formally verified my implementations, and learnt about the security of chaining policies. Although it didn’t remain in Yieldcoin, I’m happy to have that experience.

## Commercial Lessons

Licensing, copyright, contributor rights, and clear legal terms need attention from the start of commercial work. These seem obvious in retrospect, but learning them was difficult and, at one point, effectively prevented me from continuing work on my own project.

For v2, licensing was a deliberate decision and a Contributor License Agreement (CLA) was put in place for contributions. Before entering a commercial arrangement, ownership of existing work, rights to new contributions, payment, and what happens when the arrangement ends should be clear in writing and reviewed with independent legal advice.

These lessons are discussed in more detail in [this article](https://medium.com/@contractlevel/commercial-advice-for-developers-9fed0061c10e).

ACE was removed shortly before the audit once the commercial licensing cost became clear. It was difficult to remove after months of integration work, but the cost could not be justified for a bootstrapped solo project. In future, I’d establish those terms before committing that much development time.

For my next project, I’d choose something that can start earning without needing substantial additional capital to commercialize.

## Yieldcoin Roadmap

Yieldcoin will continue operating privately, with CRE already paid through at least September 2027 and LINK reserves expected to cover CCIP fees over the same period.

If deposit access opens to external users, more frequent epoch settlement would be considered.

Future maintenance would include correcting Parent rebalance-recovery finalization, crosschain configuration role separation, and revisiting token-pool capacity-error handling.

The next improvement to rebalance selection would account for the effect of Yieldcoin’s deposit on the destination strategy’s APY. If TVL grows enough to warrant splitting funds, multi-strategy support would be a major architectural upgrade requiring fresh security review.

Potential use cases include treasury management for AI agents, DAOs, businesses, HNWIs, family offices, and other protocols, as well as integration into neobanks, fintech platforms, and traditional financial systems. Yieldcoin could also be integrated into or acquired by another project.

If commercialization becomes viable, further development could include additional chains and yield-generating strategies, or separate instances for other underlying assets and stablecoins, subject to their technical requirements.

## Contract Level as a Service

Through Contract Level, I offer the engineering work demonstrated here: protocol design, system architecture, smart contract development, Chainlink integrations, testing, invariant suites, formal verification, deployment, and production operations.

Whether you need help with a specific part of an existing system or a project built from the ground up, [get in touch with Contract Level](https://contractlevel.com).
