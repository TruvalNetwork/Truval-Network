
    
        # Truval Smart Contract

A smart contract for recording prediction activities and event results on BNB Smart Chain, featuring signature-based authorization, replay protection, and transparent on-chain data records.

## Technology Stack

- Blockchain: BNB Smart Chain
- Smart Contracts: Solidity ^0.8.0
- Development Framework: Hardhat
- Libraries: OpenZeppelin Contracts v4.9.6
- Signature Verification: ECDSA
- Access Control: Ownable
- License: MIT

## Supported Networks

- BNB Smart Chain Mainnet (Chain ID: 56)

## Contract Addresses

| Network | Core Contract |
|---|---|
| BNB Smart Chain Mainnet | `0x47f885623999d63c4eCcD7F75C88ff13Df543E17` |

## Features

- On-chain recording of user predictions
- Signature-based authorization for prediction submissions
- ECDSA signature verification against the contract owner
- Replay protection to prevent duplicate signature submissions
- On-chain recording of event results
- Timestamped prediction and event result records
- Public access to individual prediction and event result records
- Global counters for tracking recorded predictions and event results
- Owner-based access control for authorized operations
- Event emissions for transparent on-chain activity tracking

## Contract Overview

TruvalContract provides on-chain infrastructure for recording user predictions and corresponding event results.

The contract supports two prediction recording methods: signature-based submissions and direct owner-authorized submissions.

For signature-based submissions, users submit prediction data accompanied by an ECDSA signature from the contract owner. The contract verifies the signature, checks that it has not been used before, and records the prediction on-chain.

Each prediction record contains the user's wallet address, event ID, prediction choice, and timestamp.

The contract owner can also directly record predictions and submit event results. All records are stored on-chain and can be retrieved through public query functions.

This mechanism provides transparent, timestamped, and verifiable records of prediction activities and event outcomes.

## Contract Functions

### Prediction Recording

- `recordPredictionWithSignature()` — Records a user prediction after verifying an ECDSA signature from the contract owner. Includes replay protection.
- `recordPrediction()` — Allows the contract owner to directly record a user prediction.

### Event Result Recording

- `recordEventResult()` — Allows the contract owner to record an event result on-chain.

### Data Retrieval

- `getPrediction()` — Retrieves an individual prediction record, including the user address, event ID, choice, and timestamp.
- `getEventResult()` — Retrieves an individual event result record, including the event ID, result, and timestamp.

### Public State Variables

- `predictionCounter` — Returns the total number of recorded predictions.
- `eventResultCounter` — Returns the total number of recorded event results.
- `predictions` — Provides access to stored prediction records.
- `eventResults` — Provides access to stored event result records.
- `usedSignatures` — Checks whether a prediction signature has already been used.
- `owner()` — Returns the current contract owner.

## Data Structures

### OnChainPrediction

Each prediction record contains:

- `userAddress` — The user's wallet address.
- `eventId` — The associated event ID.
- `choice` — The user's prediction choice:
  - `0` = Yes
  - `1` = No
  - `2` = Draw
- `timestamp` — The prediction recording timestamp.

### OnChainEventResult

Each event result record contains:

- `eventId` — The associated event ID.
- `result` — The recorded event result (valid values: 0–3).
- `timestamp` — The result recording timestamp.

## Events

- `PredictionRecorded` — Emitted when a prediction is successfully recorded, including the prediction ID, user address, event ID, and choice.
- `EventResultRecorded` — Emitted when an event result is recorded, including the event ID and result.

## Verification

The smart contract source code is available on BscScan:

https://bscscan.com/address/0x47f885623999d63c4eCcD7F75C88ff13Df543E17#code

## License

MIT
