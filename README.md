# BitNova Platform

## Overview

**BitNova** is a decentralized options trading platform built on the **Stacks blockchain** using the **Clarity** smart contract language. It enables users to **write, buy, and exercise both CALL and PUT options** with robust collateral management, protocol fees, and price oracle integration.

This platform is designed to bring **trustless financial options markets** to Bitcoin via Stacks, ensuring transparency, immutability, and security for all participants.

---

## Features

* **Full Options Lifecycle**

  * Write, purchase, and exercise CALL and PUT options.
* **SIP-010 Token Integration**

  * Collateral and settlements are handled with SIP-010 compatible tokens.
* **Collateral Management**

  * Secure validation of collateral amounts based on option type and strike price.
* **Oracle Price Feeds**

  * Options settlement depends on whitelisted price feed symbols (e.g., BTC-USD).
* **Whitelisting**

  * Governance-controlled approval of tokens and symbols for use in options.
* **Protocol Fees**

  * Sustainable fee model with governance-controlled basis point configuration.
* **User Position Tracking**

  * Real-time tracking of user-written and held options with collateral accounting.

---

## System Architecture

At a high level, **BitNova** consists of the following core components:

1. **Options Marketplace**

   * Stores option contracts with details (writer, holder, strike, expiry, premium, collateral).
   * Tracks lifecycle: `ACTIVE → EXERCISED`.

2. **Collateral & Settlement**

   * Managed via SIP-010 token transfers.
   * Ensures collateral is locked by writers and distributed properly upon exercise.

3. **User Positions**

   * Tracks written and held options.
   * Maintains user-level collateral exposure.

4. **Governance**

   * Controlled by the contract owner.
   * Manages protocol fees, token approvals, and symbol whitelisting.

5. **Price Oracle**

   * Maps allowed symbols (e.g., BTC-USD) to price data.
   * Used to calculate option settlement payouts.

---

## Contract Architecture

### Maps & Variables

* **`options`**: Stores all options by ID.
* **`user-positions`**: Tracks positions for each principal.
* **`approved-tokens`**: Registry of whitelisted SIP-010 tokens.
* **`price-feeds`**: Oracle price data (price, timestamp, source).
* **`allowed-symbols`**: Registry of whitelisted oracle symbols.
* **`next-option-id`**: Global counter for unique option IDs.
* **`contract-owner`**: Governance authority.
* **`protocol-fee-rate`**: Fee percentage (basis points).

### Public Functions

* `write-option`: Creates an option contract, locking collateral.
* `buy-option`: Purchases an active option by paying the premium.
* `exercise-option`: Exercises an option, triggering collateral payout.
* `set-protocol-fee-rate`: Updates protocol fee (owner only).
* `update-price-feed`: Updates oracle price data (owner only).
* `set-approved-token`: Approves or removes a collateral token (owner only).
* `set-allowed-symbol`: Approves or removes a price symbol (owner only).

### Read-Only Functions

* `get-option`: Fetches option details by ID.
* `get-user-position`: Returns position data for a principal.
* `get-protocol-fee-rate`: Returns the current protocol fee setting.

### Private Helpers

* `check-collateral-requirement`: Validates collateral requirements for CALL/PUT.
* `exercise-call` / `exercise-put`: Processes settlement logic.
* `get-current-price`: Fetches latest oracle price for BTC-USD.
* Validation helpers: `is-approved-token`, `is-allowed-symbol`, `is-valid-principal`, `is-valid-symbol`.

---

## Data Flow (Simplified)

1. **Writer Action – Create Option**

   * Writer locks collateral → option record created → writer position updated.

2. **Buyer Action – Purchase Option**

   * Buyer pays premium to writer → option holder updated → buyer position updated.

3. **Holder Action – Exercise Option**

   * Oracle price fetched → settlement logic executed → payout distributed between holder and writer → option marked as exercised.

4. **Governance Action – Update Parameters**

   * Owner updates fees, symbols, tokens, or oracle prices as needed.

---

## Security Considerations

* **Collateral Safety**: All collateral transfers use SIP-010 secure transfer patterns.
* **Oracle Validation**: Only whitelisted symbols and owner-updated feeds are trusted.
* **Critical Asset Protection**: Prevents removal of critical tokens/symbols (e.g., BTC-USD).
* **Authorization Controls**: Restricted governance functions to contract owner.
* **Expiry Enforcement**: Options cannot be purchased or exercised after expiry.

---

## Future Extensions

* Multi-asset oracle support for broader markets (e.g., ETH-USD, STX-USD).
* Secondary marketplace for trading options before expiry.
* Automated fee collection and distribution to DAO/governance treasury.
* Support for complex strategies (spreads, straddles, covered calls).

---

## Getting Started

### Prerequisites

* Install [Clarinet](https://github.com/hirosystems/clarinet) for local development and testing.
* Familiarity with Clarity language and SIP-010 standard.

### Deployment

1. Clone repository and open in Clarinet:

   ```bash
   clarinet console
   ```

2. Deploy contract to local testnet.
3. Configure governance (approved tokens, oracle symbols).
4. Begin writing and trading options.

---

## License

MIT License.
