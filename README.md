<div align="center">

<img src="assets/banner.jpg" width="800" alt="edge-context-router banner">

# edge-context-router

**Hybrid edge/cloud LLM routing with a local BFS knowledge graph.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6.svg)](https://www.typescriptlang.org/)

</div>

---

`edge-context-router` is a small TypeScript library that extracts a token-bounded **Minimum Viable Context (MVC)** from an in-memory graph, classifies prompt complexity (lexical fast path with optional `@xenova/transformers` cosine-similarity warmup), and dispatches the request to a registered `LOCAL` or `CLOUD` provider with automatic failover from local to cloud.

## Install

```bash
npm install edge-context-router
```

## Quick Start

```typescript
import {
  EdgeContextRouter,
  type LLMProvider,
  type MinimumViableContext,
} from 'edge-context-router';

const localProvider: LLMProvider = {
  name: 'LocalWebLLM',
  type: 'LOCAL',
  async execute(prompt: string, context: MinimumViableContext) {
    // Call your local model with context.rawText
    return `[LOCAL] ${prompt} (${context.tokenCountEstimate} tokens)`;
  },
};

const cloudProvider: LLMProvider = {
  name: 'CloudLLM',
  type: 'CLOUD',
  async execute(prompt: string, context: MinimumViableContext) {
    // Call your cloud LLM API with context.rawText
    return `[CLOUD] ${prompt} (${context.tokenCountEstimate} tokens)`;
  },
};

const router = new EdgeContextRouter({ similarityThreshold: 0.1 });
router.registerLocalProvider(localProvider);
router.registerCloudProvider(cloudProvider);

router.getGraph().addNode({
  id: 'doc_1',
  type: 'document',
  content: 'Service A delegates authentication to Service B.',
});

// Simple prompt -> routed to LOCAL (falls back to CLOUD if LOCAL throws)
const summary = await router.execute('Summarize this service', ['doc_1']);

// Complex prompt -> routed to CLOUD with extracted MVC
const design = await router.execute('Architect a failover strategy for this service', ['doc_1']);
```

See [examples/openai-routing.ts](examples/openai-routing.ts) for a complete runnable example.

## CLI

```bash
npx edge-context-router "summarize this short text"
npx edge-context-router "architect a complex distributed system"
```

The CLI uses mock `LOCAL` and `CLOUD` providers to preview routing decisions and token estimates.

## Exported API

From `src/index.ts`:

### Classes

- **`EdgeContextRouter(config?: RouterConfig)`**
  - `registerLocalProvider(provider: LLMProvider): void`
  - `registerCloudProvider(provider: LLMProvider): void`
  - `getGraph(): LocalKnowledgeGraph`
  - `execute(prompt: string, entityIds: string[]): Promise<string>` — extracts MVC (default 1500-token budget), evaluates complexity, routes to `LOCAL` or `CLOUD`, and falls back to `CLOUD` if `LOCAL` throws.
- **`LocalKnowledgeGraph`**
  - `addNode(node: GraphNode): void`
  - `addEdge(edge: GraphEdge): void` (stored bidirectionally)
  - `getNode(id: string): GraphNode | undefined`
  - `hasNode(id: string): boolean`
  - `getEdges(id: string): GraphEdge[]`
  - `getNodeCount(): number`
  - `getEdgeCount(): number`
  - `clear(): void`
  - `extractMVC(seedIds: string[], maxTokenBudget?: number, maxDepth?: number): MinimumViableContext` — BFS traversal bounded by token estimate (`ceil(words * 1.3)`) and depth (`1..10`, default `3`).
- **`SemanticScorer(config?: { similarityThreshold?: number })`**
  - `warmup(): Promise<void>` — dynamically imports `@xenova/transformers` and loads quantized `Xenova/all-MiniLM-L6-v2` embeddings; if unavailable, stays in Tier-0 lexical mode.
  - `evaluate(prompt: string): Promise<RouteDecision>`
  - `evaluateBatch(prompts: string[]): Promise<RouteDecision[]>`
- **`Router<T>`** and **`Node<T>`** — trie-based HTTP path router supporting static segments, `:param` captures, `*` wildcards, and `get`/`post`/`put`/`delete`/`find`/`findRoute`.

### Types & Enums

- `GraphNode`, `GraphEdge`, `MinimumViableContext`
- `TaskComplexity` (`SIMPLE` | `COMPLEX`)
- `RouteDecision`
- `LLMProvider`
- `RouterConfig`

### Errors

- `RouterError`
- `MissingProviderError`
- `ContextBudgetExceededError`
- `InferenceExecutionError`

## Development

```bash
npm install
npm test        # Vitest unit tests
npm run build   # tsup (ESM, CJS, .d.ts)
npm run typecheck
```

## License

[Apache-2.0](LICENSE)
