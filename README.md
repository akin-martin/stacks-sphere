# StackSphere Social Protocol

[![Clarity Version](https://img.shields.io/badge/clarity-v3-blue.svg)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/license-ISC-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-vitest-yellow.svg)](tests/)

> A sovereign social networking infrastructure built on Stacks Layer 2 that leverages Bitcoin's security model for truly decentralized human connections and cryptographically-verified social interactions.

## 🌟 Overview

StackSphere revolutionizes social networking by building upon Bitcoin's foundational principles of decentralization, censorship resistance, and cryptographic security. Unlike traditional social platforms that monetize user data, StackSphere creates a sovereign digital society where users maintain complete control over their social interactions.

### Key Features

- **🔐 Personal Data Sovereignty**: Users maintain complete control over their social graph through advanced cryptographic privacy mechanisms
- **₿ Bitcoin-Secured Identity**: Every social interaction is cryptographically verified and permanently recorded on Bitcoin's immutable ledger
- **🚫 Censorship-Resistant Communication**: No central authority can silence voices or manipulate social connections within the network
- **💰 Economic Integration**: Native Bitcoin payments enable new models of social value exchange and content monetization
- **⚡ Intelligent Optimization**: Advanced batch processing and rate limiting ensure scalability without compromising decentralization principles

## 🏗️ Architecture

### Core Components

#### User Identity Management

- **Sovereign Identity System**: Comprehensive user profile management with atomic updates
- **Privacy Configuration**: Granular privacy controls for complete data sovereignty
- **Encryption Layer**: Optional end-to-end encryption for enhanced privacy

#### Social Graph Management

- **Decentralized Connections**: Peer-to-peer social relationship management
- **Connection States**: Request pending, established, and terminated relationship tracking
- **Security Blacklist**: Advanced user safety and blocking mechanisms

#### Network Health & Optimization

- **Anti-Spam Protection**: Intelligent rate limiting with configurable quotas
- **Batch Optimization**: Adaptive processing for blockchain efficiency
- **Engagement Analytics**: Privacy-preserving user activity tracking

### Protocol Constants

```clarity
;; Account States
ACCOUNT_SUSPENDED: u0
ACCOUNT_ACTIVE: u1
ACCOUNT_RESTRICTED: u2

;; Relationship States
RELATION_REQUEST_PENDING: u0
RELATION_ESTABLISHED: u1
RELATION_TERMINATED: u2

;; Rate Limiting
DAILY_ACTION_QUOTA: u100
DAILY_CONNECTION_REQUESTS: u20
DAILY_CONTENT_UPDATES: u24
```

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 2.0
- [Node.js](https://nodejs.org/) >= 18.0
- [Stacks CLI](https://docs.stacks.co/stacks-cli)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/akin-martin/stacks-sphere.git
   cd stacks-sphere
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify contract syntax**

   ```bash
   clarinet check
   ```

4. **Run tests**

   ```bash
   npm test
   ```

### Local Development

Start the local Clarinet environment:

```bash
clarinet integrate
```

Deploy to local devnet:

```bash
clarinet deploy --devnet
```

## 📖 API Reference

### Core Functions

#### User Identity Functions

##### `update-sovereign-identity`

Updates user profile with optional parameters for atomic modifications.

```clarity
(update-sovereign-identity 
  (updated-name (optional (string-ascii 64)))
  (updated-metadata (optional (string-utf8 256)))
  (updated-encryption-key (optional (buff 32)))
  (updated-avatar-uri (optional (string-utf8 256))))
```

**Parameters:**

- `updated-name`: Optional display name (max 64 ASCII characters)
- `updated-metadata`: Optional profile metadata (max 256 UTF-8 characters)
- `updated-encryption-key`: Optional 32-byte encryption key
- `updated-avatar-uri`: Optional avatar URI (max 256 UTF-8 characters)

**Returns:** `(response bool uint)`

#### Privacy Controls

##### `configure-privacy-sovereignty`

Configures comprehensive privacy settings for user data sovereignty.

```clarity
(configure-privacy-sovereignty
  (enable-connection-discovery bool)
  (enable-activity-broadcasting bool)
  (enable-metadata-sharing bool)
  (enable-presence-tracking bool)
  (enable-avatar-visibility bool)
  (activate-encryption-layer bool))
```

**Parameters:**

- `enable-connection-discovery`: Make connections discoverable
- `enable-activity-broadcasting`: Broadcast activity status
- `enable-metadata-sharing`: Share profile metadata
- `enable-presence-tracking`: Allow online presence tracking
- `enable-avatar-visibility`: Make avatar publicly viewable
- `activate-encryption-layer`: Enable end-to-end encryption

#### Optimization

##### `optimize-user-batch-processing`

Automatically optimizes batch processing based on user behavioral patterns.

```clarity
(optimize-user-batch-processing (participant principal))
```

##### `configure-batch-parameters`

Manual batch configuration for advanced users.

```clarity
(configure-batch-parameters (desired-capacity uint))
```

#### Session Management

##### `initialize-user-session`

Initializes a new user session with privacy-preserving analytics.

```clarity
(initialize-user-session)
```

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | `ERR_USER_NOT_FOUND` | User does not exist in the network |
| 101 | `ERR_RELATIONSHIP_EXISTS` | Social relationship already exists |
| 102 | `ERR_ACCESS_DENIED` | Insufficient permissions |
| 103 | `ERR_MALFORMED_REQUEST` | Invalid request parameters |
| 104 | `ERR_USER_BLOCKED` | User is blocked |
| 105 | `ERR_ACCOUNT_SUSPENDED` | Account is suspended |
| 106 | `ERR_THROTTLE_EXCEEDED` | Rate limit exceeded |
| 107 | `ERR_BATCH_OVERFLOW` | Batch capacity exceeded |
| 108 | `ERR_BATCH_TIMEOUT` | Batch processing timeout |

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Structure

```text
tests/
├── stacks-sphere.test.ts    # Main contract tests
├── identity.test.ts         # Identity management tests
├── privacy.test.ts          # Privacy controls tests
├── optimization.test.ts     # Batch optimization tests
└── integration.test.ts      # End-to-end integration tests
```

### Writing Tests

Example test structure:

```typescript
import { describe, expect, it } from "vitest";

describe("StackSphere Protocol", () => {
  it("should update user identity", () => {
    const { result } = simnet.callPublicFn(
      "stacks-sphere",
      "update-sovereign-identity",
      [
        Cl.some(Cl.stringAscii("Alice")),
        Cl.none(),
        Cl.none(),
        Cl.none()
      ],
      address1
    );
    expect(result).toBeOk(Cl.bool(true));
  });
});
```

## 🔒 Security Considerations

### Rate Limiting

The protocol implements sophisticated rate limiting to prevent abuse:

- **Daily Action Quota**: 100 actions per 24-hour period
- **Connection Requests**: 20 requests per day
- **Content Updates**: 24 updates per day

### Privacy Protection

- **Granular Controls**: Users can configure each aspect of their privacy
- **Encryption Support**: Optional end-to-end encryption for sensitive data
- **Data Sovereignty**: Users maintain complete control over their information

### Anti-Spam Measures

- **Intelligent Throttling**: Automatic reset and adaptive quotas
- **Behavioral Analysis**: Pattern-based abuse detection
- **Security Blacklists**: User-controlled blocking mechanisms

## 🛠️ Development

### Project Structure

```text
stacks-sphere/
├── contracts/
│   └── stacks-sphere.clar       # Main protocol contract
├── tests/
│   └── stacks-sphere.test.ts    # Test suite
├── settings/
│   ├── Devnet.toml             # Development configuration
│   ├── Testnet.toml            # Testnet configuration
│   └── Mainnet.toml            # Mainnet configuration
├── Clarinet.toml               # Clarinet project configuration
├── package.json                # Node.js dependencies
└── vitest.config.js           # Test configuration
```

### Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Code Style

- Follow [Clarity best practices](https://docs.stacks.co/clarity/language-overview)
- Use descriptive function and variable names
- Include comprehensive documentation
- Write tests for all new features

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🏆 Acknowledgments

- Built on [Stacks](https://stacks.org) blockchain
- Powered by [Bitcoin](https://bitcoin.org) security
- Developed with [Clarinet](https://github.com/hirosystems/clarinet)

---

*StackSphere: Empowering digital sovereignty through Bitcoin-secured social networking.*
