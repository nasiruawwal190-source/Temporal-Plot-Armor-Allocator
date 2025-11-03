# Temporal Plot Armor Allocator

A decentralized narrative immunity system built on Stacks blockchain that assigns plot armor to users during chaotic weeks, ensuring everything improbably works out in their favor.

## Overview

The Temporal Plot Armor Allocator is a smart contract system designed to provide narrative immunity through two core mechanisms:

1. **Foreshadowing Injection** - Subtly inserts clues into calendars and chats to justify later successes
2. **Unlikely Convenience Orchestration** - Arranges last-minute coincidences that resolve blockers right on cue

## Architecture

The system consists of two primary smart contracts:

### Foreshadowing Injector Contract

This contract manages the injection of narrative foreshadowing elements into user timelines. It:
- Tracks foreshadowing events with timestamps
- Associates clues with future outcomes
- Validates the plausibility of narrative arcs
- Manages foreshadowing credits and allocation

### Unlikely Convenience Orchestrator Contract

This contract orchestrates serendipitous events that resolve blockers. It:
- Registers coincidence events with probability scores
- Tracks blocker resolution patterns
- Manages convenience credits
- Validates timing and plausibility constraints

## Features

- **Decentralized Plot Armor** - Distributed narrative immunity without centralized control
- **Transparent Foreshadowing** - All narrative elements recorded on-chain
- **Probability-Based Orchestration** - Coincidences weighted by believability scores
- **User-Controlled Activation** - Users manage when to activate their plot armor
- **Credit-Based System** - Fair allocation of narrative resources

## Smart Contract Details

### Data Structures

Both contracts use efficient Clarity data structures including:
- Maps for user balances and event tracking
- Variables for system-wide parameters
- Lists for event histories and pending operations

### Core Functions

**Foreshadowing Injector:**
- `inject-foreshadowing` - Create new foreshadowing events
- `validate-outcome` - Confirm foreshadowing paid off
- `allocate-credits` - Distribute foreshadowing resources
- `get-user-foreshadowing` - Query user's active foreshadowing

**Unlikely Convenience Orchestrator:**
- `orchestrate-convenience` - Trigger a convenient coincidence
- `resolve-blocker` - Mark a blocker as resolved
- `calculate-probability` - Determine event plausibility
- `get-convenience-history` - View past orchestrated events

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Stacks wallet for deployment
- Basic understanding of Clarity language

### Installation

```bash
# Clone the repository
git clone https://github.com/nasiruawwal190-source/Temporal-Plot-Armor-Allocator.git

# Navigate to project directory
cd Temporal-Plot-Armor-Allocator

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Development

```bash
# Create new contract
clarinet contract new <contract-name>

# Check contracts
clarinet check

# Run local console
clarinet console
```

## Usage Examples

### Injecting Foreshadowing

```clarity
(contract-call? .foreshadowing-injector inject-foreshadowing 
  "Meeting mention at coffee shop" 
  u1000 
  u7)
```

### Orchestrating Convenience

```clarity
(contract-call? .unlikely-convenience-orchestrator orchestrate-convenience 
  "Last-minute meeting cancellation" 
  u850 
  u1)
```

## Security Considerations

- All functions include proper authentication checks
- Credit balances prevent infinite resource allocation
- Probability scores ensure realistic narrative constraints
- Time-based validations prevent retroactive manipulation

## Testing

The project includes comprehensive test suites for both contracts:

```bash
# Run all tests
clarinet test

# Run specific test file
clarinet test tests/foreshadowing-injector_test.ts
```

## Deployment

1. Configure your deployment network in `settings/` folder
2. Update `Clarinet.toml` with contract details
3. Deploy using Clarinet or Hiro Platform

```bash
# Deploy to devnet
clarinet integrate

# Deploy to testnet/mainnet
# Use Hiro Platform or clarinet deploy
```

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Acknowledgments

- Built with Clarity and Clarinet
- Powered by Stacks blockchain
- Inspired by narrative causality and storytelling mechanics

## Contact

For questions or support, please open an issue on GitHub.

---

**Note:** This is an experimental narrative immunity system. Plot armor effectiveness may vary based on network congestion and narrative coherence scores.
