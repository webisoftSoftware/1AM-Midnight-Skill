# DApp Connector API Reference

## InitialAPI (`window.midnight['1am']`)

| Property | Type | Value |
|----------|------|-------|
| `name` | string | `'1AM'` |
| `apiVersion` | string | `'4.0.0'` |
| `icon` | string | Base64 icon URL |
| `connect(networkId)` | function | Returns ConnectedAPI |

## ConnectedAPI

### Balances & Addresses

| Method | Returns |
|--------|---------|
| `getShieldedBalances()` | `Record<tokenType, bigint>` |
| `getUnshieldedBalances()` | `Record<tokenType, bigint>` |
| `getDustBalance()` | `{ cap: bigint, balance: bigint }` |
| `getShieldedAddresses()` | `{ shieldedAddress, shieldedCoinPublicKey, shieldedEncryptionPublicKey }` |
| `getUnshieldedAddress()` | `{ unshieldedAddress }` |
| `getDustAddress()` | `{ dustAddress }` |

### Configuration

| Method | Returns |
|--------|---------|
| `getConfiguration()` | `{ networkId, indexerUri, indexerWsUri, proverServerUri, substrateNodeUri }` |
| `getConnectionStatus()` | `{ status: 'connected' \| 'disconnected', networkId }` |

### Transactions

| Method | Params | Returns | Description |
|--------|--------|---------|-------------|
| `balanceUnsealedTransaction(txHex)` | hex string | `{ tx: string }` | Balance proved tx with server dust |
| `balanceSealedTransaction(txHex)` | hex string | `{ tx: string }` | Balance sealed tx |
| `submitTransaction(txHex)` | hex string | void | Broadcast to chain |

### Token Operations

| Method | Params | Returns |
|--------|--------|---------|
| `makeTransfer(outputs)` | `DesiredOutput[]` | `{ tx: string }` |
| `makeIntent(inputs, outputs, options)` | `DesiredInput[], DesiredOutput[], { intentId, payFees }` | `{ tx: string }` |

### Proving

| Method | Params | Returns |
|--------|--------|---------|
| `getProvingProvider(keyMaterialProvider)` | KeyMaterialProvider | ProvingProvider with `prove()` and `check()` |

### Signing

| Method | Params | Returns |
|--------|--------|---------|
| `signData(data, options)` | `string, { encoding, keyType }` | `{ data, signature, verifyingKey }` |

## Types

```typescript
interface DesiredOutput {
  kind: 'shielded' | 'unshielded';
  type: string;  // token type
  value: bigint;
  recipient: string;
}

interface DesiredInput {
  kind: 'shielded' | 'unshielded';
  type: string;
  value: bigint;
}
```
