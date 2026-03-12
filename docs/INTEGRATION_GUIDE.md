# Ordinals API Integration Guide

A comprehensive guide for integrating with the Hiro Ordinals API to build applications around Bitcoin Ordinals and BRC-20 tokens.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Inscription Queries](#inscription-queries)
3. [BRC-20 Token Integration](#brc-20-token-integration)
4. [Satoshi Tracking](#satoshi-tracking)
5. [Advanced Patterns](#advanced-patterns)
6. [Real-World Examples](#real-world-examples)

## Getting Started

### Base Configuration

```typescript
const ORDINALS_API_BASE = 'https://api.hiro.so/ordinals/v1';

interface APIConfig {
  apiKey?: string;
  timeout?: number;
}

class OrdinalsClient {
  private baseUrl: string;
  private config: APIConfig;

  constructor(config: APIConfig = {}) {
    this.baseUrl = ORDINALS_API_BASE;
    this.config = config;
  }

  async fetch<T>(endpoint: string, params?: Record<string, any>): Promise<T> {
    const url = new URL(`${this.baseUrl}${endpoint}`);
    
    if (params) {
      Object.entries(params).forEach(([key, value]) => {
        if (value !== undefined) {
          url.searchParams.set(key, String(value));
        }
      });
    }

    const headers: Record<string, string> = {
      'Accept': 'application/json'
    };

    if (this.config.apiKey) {
      headers['X-API-Key'] = this.config.apiKey;
    }

    const response = await fetch(url.toString(), { headers });
    
    if (!response.ok) {
      throw new Error(`API Error: ${response.status} ${response.statusText}`);
    }

    return response.json();
  }
}
```

## Inscription Queries

### Fetch Inscription by ID

```typescript
interface Inscription {
  id: string;
  number: number;
  address: string;
  genesis_address: string;
  genesis_block_height: number;
  genesis_block_hash: string;
  genesis_tx_id: string;
  genesis_fee: string;
  genesis_timestamp: number;
  tx_id: string;
  location: string;
  output: string;
  value: string;
  offset: string;
  sat_ordinal: string;
  sat_rarity: string;
  sat_coinbase_height: number;
  mime_type: string;
  content_type: string;
  content_length: number;
  timestamp: number;
  curse_type: string | null;
  recursive: boolean;
  recursion_refs: string[] | null;
}

async function getInscription(client: OrdinalsClient, inscriptionId: string): Promise<Inscription> {
  return client.fetch<Inscription>(`/inscriptions/${inscriptionId}`);
}

// Example usage
const client = new OrdinalsClient();
const inscription = await getInscription(client, 'abc123i0');
console.log(`Inscription #${inscription.number} - ${inscription.mime_type}`);
```

### Search Inscriptions with Filters

```typescript
interface InscriptionSearchParams {
  mime_type?: string[];
  rarity?: ('common' | 'uncommon' | 'rare' | 'epic' | 'legendary' | 'mythic')[];
  address?: string;
  genesis_block?: number;
  from_number?: number;
  to_number?: number;
  recursive?: boolean;
  cursed?: boolean;
  offset?: number;
  limit?: number;
}

interface PaginatedResponse<T> {
  limit: number;
  offset: number;
  total: number;
  results: T[];
}

async function searchInscriptions(
  client: OrdinalsClient,
  params: InscriptionSearchParams
): Promise<PaginatedResponse<Inscription>> {
  return client.fetch<PaginatedResponse<Inscription>>('/inscriptions', params);
}

// Find all image inscriptions for an address
const images = await searchInscriptions(client, {
  address: 'bc1p...',
  mime_type: ['image/png', 'image/jpeg', 'image/webp', 'image/gif'],
  limit: 50
});
```

### Fetch Inscription Content

```typescript
async function getInscriptionContent(inscriptionId: string): Promise<Blob> {
  const response = await fetch(
    `${ORDINALS_API_BASE}/inscriptions/${inscriptionId}/content`
  );
  return response.blob();
}

// Display inscription image
async function displayInscription(inscriptionId: string, container: HTMLElement) {
  const inscription = await getInscription(client, inscriptionId);
  
  if (inscription.mime_type.startsWith('image/')) {
    const blob = await getInscriptionContent(inscriptionId);
    const url = URL.createObjectURL(blob);
    
    const img = document.createElement('img');
    img.src = url;
    img.alt = `Inscription #${inscription.number}`;
    container.appendChild(img);
  }
}
```

## BRC-20 Token Integration

### List BRC-20 Tokens

```typescript
interface BRC20Token {
  ticker: string;
  inscription_id: string;
  inscription_number: number;
  max_supply: string;
  mint_limit: string;
  decimals: number;
  deploy_timestamp: number;
  minted_supply: string;
  tx_count: number;
  address_count: number;
}

async function getBRC20Tokens(
  client: OrdinalsClient,
  params: { offset?: number; limit?: number; ticker?: string[] } = {}
): Promise<PaginatedResponse<BRC20Token>> {
  return client.fetch<PaginatedResponse<BRC20Token>>('/brc-20/tokens', params);
}

// Get specific token details
const ordiToken = await getBRC20Tokens(client, { ticker: ['ordi'] });
console.log(`ORDI Supply: ${ordiToken.results[0].minted_supply}/${ordiToken.results[0].max_supply}`);
```

### Get BRC-20 Balances for Address

```typescript
interface BRC20Balance {
  ticker: string;
  available_balance: string;
  transferable_balance: string;
  overall_balance: string;
}

async function getBRC20Balances(
  client: OrdinalsClient,
  address: string
): Promise<PaginatedResponse<BRC20Balance>> {
  return client.fetch<PaginatedResponse<BRC20Balance>>(`/brc-20/balances/${address}`);
}

// Check all BRC-20 holdings
const balances = await getBRC20Balances(client, 'bc1p...');
balances.results.forEach(({ ticker, overall_balance }) => {
  console.log(`${ticker}: ${overall_balance}`);
});
```

### Track BRC-20 Activity

```typescript
interface BRC20Activity {
  operation: 'deploy' | 'mint' | 'transfer';
  ticker: string;
  inscription_id: string;
  block_height: number;
  block_hash: string;
  tx_id: string;
  address: string;
  transfer_recipients: string[];
  amount: string;
  timestamp: number;
}

async function getBRC20Activity(
  client: OrdinalsClient,
  params: {
    ticker?: string;
    operation?: ('deploy' | 'mint' | 'transfer')[];
    address?: string;
    offset?: number;
    limit?: number;
  } = {}
): Promise<PaginatedResponse<BRC20Activity>> {
  return client.fetch<PaginatedResponse<BRC20Activity>>('/brc-20/activity', params);
}

// Track recent mints for a token
const mints = await getBRC20Activity(client, {
  ticker: 'ordi',
  operation: ['mint'],
  limit: 100
});
```

## Satoshi Tracking

### Get Satoshi Information

```typescript
interface Satoshi {
  coinbase_height: number;
  cycle: number;
  decimal: string;
  degree: string;
  epoch: number;
  name: string;
  offset: number;
  percentile: string;
  period: number;
  rarity: string;
}

async function getSatoshi(client: OrdinalsClient, ordinal: string): Promise<Satoshi> {
  return client.fetch<Satoshi>(`/sats/${ordinal}`);
}

// Check rarity of a satoshi
const sat = await getSatoshi(client, '1000000000000000');
console.log(`Sat rarity: ${sat.rarity}`);
```

### List Inscriptions on a Satoshi

```typescript
async function getSatoshiInscriptions(
  client: OrdinalsClient,
  ordinal: string
): Promise<PaginatedResponse<Inscription>> {
  return client.fetch<PaginatedResponse<Inscription>>(`/sats/${ordinal}/inscriptions`);
}
```

## Advanced Patterns

### Pagination Iterator

```typescript
async function* paginateAll<T>(
  client: OrdinalsClient,
  endpoint: string,
  params: Record<string, any> = {},
  pageSize = 60
): AsyncGenerator<T[], void, unknown> {
  let offset = 0;
  
  while (true) {
    const response = await client.fetch<PaginatedResponse<T>>(endpoint, {
      ...params,
      offset,
      limit: pageSize
    });
    
    if (response.results.length === 0) break;
    
    yield response.results;
    
    offset += response.results.length;
    if (offset >= response.total) break;
  }
}

// Iterate through all inscriptions for an address
for await (const batch of paginateAll<Inscription>(
  client,
  '/inscriptions',
  { address: 'bc1p...' }
)) {
  console.log(`Processing ${batch.length} inscriptions`);
  await processBatch(batch);
}
```

### Real-Time Updates with Polling

```typescript
interface PollingConfig {
  pollInterval: number;
  onNewInscription: (inscription: Inscription) => void;
  onError: (error: Error) => void;
}

function pollForNewInscriptions(
  client: OrdinalsClient,
  address: string,
  config: PollingConfig
): () => void {
  let lastSeenNumber = 0;
  let running = true;

  async function poll() {
    while (running) {
      try {
        const response = await searchInscriptions(client, {
          address,
          from_number: lastSeenNumber + 1,
          limit: 60
        });

        for (const inscription of response.results) {
          config.onNewInscription(inscription);
          if (inscription.number > lastSeenNumber) {
            lastSeenNumber = inscription.number;
          }
        }
      } catch (error) {
        config.onError(error as Error);
      }

      await new Promise(resolve => setTimeout(resolve, config.pollInterval));
    }
  }

  poll();

  return () => { running = false; };
}

// Start monitoring
const stop = pollForNewInscriptions(client, 'bc1p...', {
  pollInterval: 30000,
  onNewInscription: (insc) => console.log(`New inscription: #${insc.number}`),
  onError: (err) => console.error(err)
});
```

## Real-World Examples

### NFT Gallery Component

```typescript
interface GalleryItem {
  inscription: Inscription;
  contentUrl: string;
}

async function buildNFTGallery(address: string): Promise<GalleryItem[]> {
  const gallery: GalleryItem[] = [];
  
  const inscriptions = await searchInscriptions(client, {
    address,
    mime_type: ['image/png', 'image/jpeg', 'image/webp', 'image/gif', 'image/svg+xml'],
    limit: 100
  });

  for (const inscription of inscriptions.results) {
    gallery.push({
      inscription,
      contentUrl: `${ORDINALS_API_BASE}/inscriptions/${inscription.id}/content`
    });
  }

  return gallery;
}
```

### Portfolio Tracker

```typescript
interface Portfolio {
  address: string;
  inscriptionCount: number;
  brc20Holdings: BRC20Balance[];
  rareSatCount: number;
}

async function getPortfolio(address: string): Promise<Portfolio> {
  const [inscriptions, brc20] = await Promise.all([
    searchInscriptions(client, { address, limit: 1 }),
    getBRC20Balances(client, address)
  ]);

  // Count rare satoshis
  let rareSatCount = 0;
  for await (const batch of paginateAll<Inscription>(
    client,
    '/inscriptions',
    { address, rarity: ['uncommon', 'rare', 'epic', 'legendary', 'mythic'] }
  )) {
    rareSatCount += batch.length;
  }

  return {
    address,
    inscriptionCount: inscriptions.total,
    brc20Holdings: brc20.results,
    rareSatCount
  };
}
```

## Error Handling Best Practices

```typescript
class OrdinalsAPIError extends Error {
  constructor(
    public status: number,
    public statusText: string,
    public endpoint: string
  ) {
    super(`Ordinals API Error: ${status} ${statusText} at ${endpoint}`);
    this.name = 'OrdinalsAPIError';
  }
}

async function fetchWithErrorHandling<T>(
  client: OrdinalsClient,
  endpoint: string,
  params?: Record<string, any>
): Promise<T> {
  try {
    return await client.fetch<T>(endpoint, params);
  } catch (error) {
    if (error instanceof Error && error.message.includes('404')) {
      throw new OrdinalsAPIError(404, 'Not Found', endpoint);
    }
    throw error;
  }
}
```

## Additional Resources

- [Ordinals API Reference](https://docs.hiro.so/ordinals)
- [BRC-20 Specification](https://domo-2.gitbook.io/brc-20-experiment/)
- [Ordinals Theory](https://docs.ordinals.com/)

---

*This guide is maintained by the community. Contributions welcome!*
