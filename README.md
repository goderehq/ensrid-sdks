# Ensrid Client SDKs 🧰

Official SDKs for integrating the Ensrid Trust Layer into your applications.

Supported (and planned) platforms:

- ✅ Node.js / TypeScript
- ⏳ Flutter (Planned)
- ⏳ Python (Planned)
- ⏳ Others based on partner demand

---

## Quick Start (Node.js / TypeScript)

```ts
import { EnsridClient } from '@ensrid/node';

const ensrid = new EnsridClient({
  apiKey: process.env.ENSRID_API_KEY!,
  baseUrl: 'https://api.ensrid.io',
});

// 1. Initiate a Handshake
const handshake = await ensrid.handshakes.initiate({
  amount: 5000,
  currency: 'NGN',
  riskTier: 'T1', // e.g. T1 = standard, T2 = high value, etc.
  customerId: 'cust_123',
  merchantId: 'merch_456',
});

// 2. Verify a Handshake (e.g. after PIN entry)
const result = await ensrid.handshakes.verify({
  handshakeId: handshake.id,
  pin: '1234',
});

console.log(result.state); // e.g. 'SETTLED'
```
