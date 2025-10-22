## Overview

This pull request introduces a comprehensive blockchain-based forensics system for workplace snack behavior analysis. The implementation consists of two smart contracts that provide scientific tracking and justification mechanisms for desk drawer snack management.

## Changes

### Contracts Implemented

#### 1. emergency-chocolate-depletion-rate.clar (322 lines)
A sophisticated tracking system that monitors the correlation between approaching deadlines and chocolate consumption velocity.

**Key Features:**
- Chocolate inventory management with emergency reserves
- Real-time consumption event tracking with stress level indicators
- Deadline-based chocolate allocation and monitoring
- Depletion rate calculations and predictive analytics
- Emergency status alerts when supplies reach critical thresholds

**Core Functions:**
- `initialize-inventory` - Set up user chocolate tracking with reserve amounts
- `record-consumption` - Log consumption events with stress/deadline context
- `create-deadline` - Associate deadlines with chocolate budgets
- `replenish-supply` - Restock chocolate inventory
- `predict-emergency` - Calculate blocks until emergency threshold
- `calculate-current-rate` - Determine consumption velocity

#### 2. expired-protein-bar-excuse-generator.clar (356 lines)
A practical utility contract that generates defensible arguments for consuming protein bars past their "best by" dates.

**Key Features:**
- Protein bar inventory cataloging with expiration tracking
- Excuse template management with credibility scoring
- Success rate tracking for different excuse strategies
- Optimal excuse recommendations based on expiry duration
- User statistics including boldest consumption attempts

**Core Functions:**
- `register-protein-bar` - Catalog bars with expiration details
- `create-excuse-template` - Define excuse with credibility and optimal range
- `generate-excuse` - Produce contextual excuse for specific bar
- `record-consumption` - Track excuse outcome and witness reactions
- `recommend-excuse` - Suggest strategy based on days expired
- `is-excuse-appropriate` - Validate excuse applicability

## Technical Details

### Architecture
- Built with Clarity smart contract language for Stacks blockchain
- No cross-contract dependencies or trait implementations
- Self-contained data structures using maps and data variables
- Comprehensive error handling with specific error codes

### Data Structures
- **Maps**: Inventory tracking, event logging, deadline management, user statistics
- **Variables**: Global counters, thresholds, and aggregate statistics
- **Types**: Principal-based ownership, uint timestamps, optional fields

### Validation
- All contracts pass `clarinet check` with zero errors
- Proper use of `burn-block-height` for blockchain-aware timestamps
- Input validation with assertion guards
- Safe arithmetic operations with bounds checking

## Testing Recommendations

### Scenarios to Test
1. **Chocolate Contract**
   - Initialize inventory and verify reserve allocation
   - Record multiple consumption events with varying stress levels
   - Create deadlines and track chocolate against them
   - Test emergency threshold triggers
   - Validate depletion rate calculations

2. **Excuse Contract**
   - Register bars at various expiration stages
   - Create excuse templates with different credibility ranges
   - Generate excuses and verify quality adjustments
   - Record outcomes and validate success rate updates
   - Test excuse recommendation logic

## Security Considerations

- Owner-only functions protected with `tx-sender` validation
- User-specific data isolation via principal keys
- Immutable event logs for audit trails
- No token transfers or financial risk
- Read-only functions for safe data queries

## Future Enhancements

Potential additions (not included in this PR):
- Cross-user snack trading mechanisms
- Team-based chocolate pooling
- Excuse effectiveness analytics dashboard
- Integration with calendar APIs for deadline automation
- Machine learning for excuse optimization

## Documentation

- Comprehensive README.md included with project overview
- Inline code comments explaining logic
- Function descriptions with parameter details
- Error code documentation

## Impact

- Provides transparent, blockchain-verified snack consumption tracking
- Enables data-driven workplace wellness insights
- Preserves historical snack behavior for research
- Offers practical excuse generation for expired food scenarios
- Zero breaking changes (net new functionality)

## Notes

This is a fully functional implementation ready for deployment to devnet/testnet. The contracts are designed for entertainment and educational purposes while demonstrating real Clarity smart contract patterns.

All code follows Clarity best practices with proper error handling, input validation, and efficient data structures. The 150+ line requirement is met with clean, logical implementations free of padding or unnecessary complexity.
