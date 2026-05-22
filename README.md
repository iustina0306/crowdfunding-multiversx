# Crowdfunding DApp — MultiversX

A decentralized crowdfunding application built on the MultiversX blockchain. The smart contract lets a project owner launch a campaign with a funding target and a deadline; anyone can contribute EGLD until the deadline, and at the end there are two outcomes: if the target is reached, the owner claims all the funds, and if it is not reached, each contributor can withdraw their full deposit. All business logic (accepting funds, computing the status, access control on claiming, refunds) lives in the on-chain contract; the frontend reads the live state from the blockchain and displays it to the user.

## Platform

- **Blockchain:** MultiversX (Devnet)
- **Smart contract:** Rust, `multiversx-sc` framework
- **Frontend:** React (single-file HTML, no build step), querying the public Devnet API
- **Wallet:** MultiversX Web Wallet / DeFi Wallet (Devnet)

## Deployed contract address (Devnet)

```
erd1qqqqqqqqqqqqqpgqsyz6c9jnhpa6820y69p8we7t3gcghrrl8tmqlulkar
```

View the contract in the explorer:
https://devnet-explorer.multiversx.com/accounts/erd1qqqqqqqqqqqqqpgqsyz6c9jnhpa6820y69p8we7t3gcghrrl8tmqlulkar

## Running the frontend locally

The frontend is a single `index.html` file that includes React via CDN — it requires no `npm install` or build step.

1. Download the `index.html` file from the repo.
2. Open it directly in a browser (double-click), or serve it locally with a static server, for example:
   ```
   npx serve .
   ```
   then open the printed address (usually `http://localhost:3000`).

On load, the page automatically reads the campaign target, current funds, deadline, and status from Devnet, by calling the contract's read-only (`#[view]`) functions.

The contract address is configured in `index.html`, in the `CONTRACT_ADDRESS` constant.

## Main contract endpoints

| Endpoint | Type | Description |
|---|---|---|
| `init(target, deadline)` | constructor (`#[init]`) | Runs once, at deployment. Sets the accepted token (EGLD), the funding target, and the deadline. |
| `fund()` | `#[endpoint]` `#[payable]` | Accepts an EGLD payment and adds it to the caller's deposit. Rejects funds after the deadline. |
| `claim()` | `#[endpoint]` | If the target was reached, only the owner claims all funds. If it failed, each contributor withdraws their own deposit. |
| `status()` | `#[view]` | Returns the campaign state: FundingPeriod, Successful, or Failed. Computed from time + deadline + balance (not stored). |
| `getCurrentFunds()` | `#[view]` | Total EGLD balance held by the contract. |
| `getTarget()` | `#[view]` | The funding target. |
| `getDeadline()` | `#[view]` | The deadline (timestamp in milliseconds). |
| `getDeposit(donor)` | `#[view]` | How much a given address has deposited. |
| `getCrowdfundingTokenId()` | `#[view]` | The token accepted by the campaign (EGLD). |

## Project structure

```
crowdfunding/
├── src/crowdfunding.rs        # the smart contract (business logic)
├── output/                    # compiled artifacts (.wasm, .abi.json)
├── interactor/                # Rust interactor for deploy / fund / claim / status
├── index.html                # the React frontend (UI)
└── README.md
```

## Technical notes

- All amounts are expressed internally in wei (1 EGLD = 10^18 wei).
- The deadline is a timestamp in milliseconds, compared against the network's getBlockTimestampMillis().
- The status is not stored on-chain; it is computed on every call — a design choice that avoids needing an update transaction exactly at the deadline.
- Anti-reentrancy pattern: in the refund branch, the deposit is cleared (clear()) before transferring funds (the lesson from the DAO hack).

## Testnet & faucet

- Network: MultiversX Devnet
- Test EGLD faucet: the MultiversX Web Wallet (Devnet) faucet, or https://r3d4.fr/faucet
