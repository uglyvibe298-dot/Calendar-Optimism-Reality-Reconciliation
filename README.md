# Calendar-Optimism-Reality-Reconciliation

A Clarity smart contract system that bridges the gap between optimistic time planning and actual time usage patterns. This project provides on-chain validation and tracking mechanisms to identify scheduling inconsistencies and time allocation behaviors.

## Overview

The Calendar-Optimism-Reality-Reconciliation system compares scheduled workout times against actual Netflix binges and other time allocation discrepancies through two specialized smart contracts deployed on the Stacks blockchain.

## Core Contracts

### 1. time-block-fantasy-detector

Identifies impossibly optimistic 30-minute task estimates by analyzing task duration patterns and comparing planned vs. actual completion times.

**Key Features:**
- Records planned task durations and actual completion times
- Calculates optimism ratios for individual tasks
- Maintains historical data for pattern recognition
- Provides queryable metrics on time estimation accuracy

### 2. buffer-time-evaporation-tracker

Monitors the mysterious disappearance of scheduled breaks by tracking buffer time allocations and their actual utilization.

**Key Features:**
- Logs scheduled buffer periods with timestamps
- Tracks buffer time consumption events
- Identifies patterns of buffer time erosion
- Generates reports on break preservation rates

## Technical Architecture

### Smart Contract Design

Both contracts follow a modular design pattern with:
- Data storage using Clarity maps and variables
- Public functions for data submission
- Read-only functions for querying statistics
- Event logging for transparency
- Access control mechanisms

### Data Structures

The contracts utilize:
- **Maps** for storing task records indexed by unique identifiers
- **Variables** for maintaining global counters and aggregates
- **Tuples** for complex data relationships
- **Lists** for historical tracking

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js 16+ (for testing)
- Git

### Setup

```bash
# Clone the repository
git clone <repository-url>
cd Calendar-Optimism-Reality-Reconciliation

# Install dependencies
npm install

# Run contract checks
clarinet check

# Run tests
npm test
```

## Usage

### Deploying Contracts

```bash
# Deploy to devnet
clarinet integrate

# Deploy to testnet/mainnet
clarinet publish
```

### Interacting with Contracts

#### time-block-fantasy-detector

```clarity
;; Submit a task estimate
(contract-call? .time-block-fantasy-detector submit-task-estimate 
  u1 
  u30 
  "Write documentation")

;; Record actual completion
(contract-call? .time-block-fantasy-detector record-actual-time 
  u1 
  u120)

;; Query optimism ratio
(contract-call? .time-block-fantasy-detector get-task-optimism-ratio u1)
```

#### buffer-time-evaporation-tracker

```clarity
;; Schedule a buffer period
(contract-call? .buffer-time-evaporation-tracker schedule-buffer 
  u1 
  u15 
  u1729612800)

;; Record buffer consumption
(contract-call? .buffer-time-evaporation-tracker consume-buffer-time 
  u1 
  u10)

;; Check remaining buffer
(contract-call? .buffer-time-evaporation-tracker get-remaining-buffer u1)
```

## Development

### Project Structure

```
Calendar-Optimism-Reality-Reconciliation/
├── contracts/
│   ├── time-block-fantasy-detector.clar
│   └── buffer-time-evaporation-tracker.clar
├── tests/
│   ├── time-block-fantasy-detector.test.ts
│   └── buffer-time-evaporation-tracker.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

### Running Tests

```bash
# Run all tests
npm test

# Run specific contract tests
npm test -- time-block-fantasy-detector

# Run with coverage
npm run test:coverage
```

### Code Quality

```bash
# Check contract syntax
clarinet check

# Analyze contract complexity
clarinet analyze
```

## Contract Specifications

### time-block-fantasy-detector

**Constants:**
- `contract-owner`: Principal
- `err-owner-only`: Error code for unauthorized access
- `err-task-not-found`: Error code for missing tasks
- `err-invalid-duration`: Error code for invalid time values

**Data Maps:**
- `tasks`: Maps task-id to task details (estimated-duration, actual-duration, description)
- `task-metrics`: Maps task-id to optimism ratio calculations

**Public Functions:**
- `submit-task-estimate(task-id, estimated-minutes, description)`
- `record-actual-time(task-id, actual-minutes)`
- `calculate-optimism-ratio(task-id)`

**Read-Only Functions:**
- `get-task-details(task-id)`
- `get-task-optimism-ratio(task-id)`
- `get-total-tasks()`

### buffer-time-evaporation-tracker

**Constants:**
- `contract-owner`: Principal
- `err-owner-only`: Error code for unauthorized access
- `err-buffer-not-found`: Error code for missing buffer entries
- `err-insufficient-buffer`: Error code for over-consumption

**Data Maps:**
- `buffer-schedules`: Maps buffer-id to schedule details
- `buffer-consumption`: Maps buffer-id to consumption tracking

**Public Functions:**
- `schedule-buffer(buffer-id, duration-minutes, scheduled-timestamp)`
- `consume-buffer-time(buffer-id, consumed-minutes)`
- `calculate-evaporation-rate(buffer-id)`

**Read-Only Functions:**
- `get-buffer-details(buffer-id)`
- `get-remaining-buffer(buffer-id)`
- `get-evaporation-rate(buffer-id)`

## Security Considerations

- All state-changing functions include access control checks
- Input validation prevents invalid data submission
- Read-only functions cannot modify state
- No cross-contract calls minimize attack surface
- No trait implementations reduce complexity

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Support

For questions, issues, or contributions, please open an issue in the GitHub repository.

## Acknowledgments

Built with Clarity for the Stacks blockchain ecosystem.
