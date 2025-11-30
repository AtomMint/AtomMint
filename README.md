# AtomMint

**A zero-code Solana microtool hatchery for agents, scanners, and SDK modules.**

AtomMint is a foundational architecture for generating deployable Solana microtools from simple specifications. Describe what you want, and AtomMint generates the scaffold code for agents, scanners, and SDK modules.

## What is AtomMint?

AtomMint is designed to be the foundation for a future system where users can describe microtools in plain language or structured specs, and AtomMint generates production-ready code scaffolds. This first version focuses on establishing a clean, extensible architecture with strong typing and a clear generation pipeline.

### Features

- **Spec-Driven Generation**: Define microtools using strongly-typed `AtomMintSpec` and `ToolSpec` interfaces
- **Multiple Tool Types**: Generate agents (trading/monitoring workflows), scanners (on-chain listeners), and SDK modules (reusable utilities)
- **Validation Pipeline**: Built-in validation ensures specs are correct before generation
- **Extensible Architecture**: Clean separation between specs, engine, validators, and generators
- **TypeScript-First**: Full type safety throughout the codebase

## Quickstart

### Installation

```bash
npm install
```

### Run Demo

```bash
npm run demo
```

This will run the example agent spec and generate a scaffold.

### Build

```bash
npm run build
```

This compiles TypeScript to both CommonJS and ES modules in the `dist/` directory.

### Type Checking

```bash
npm run typecheck
```

### Linting

```bash
npm run lint
```

## High-Level Architecture

AtomMint follows a three-layer architecture:

1. **Spec Layer**: `AtomMintSpec` and `ToolSpec` define what to generate
2. **Engine Layer**: `atomMintEngine` orchestrates validation and generation
3. **Generator Layer**: Specialized generators create scaffolds for each tool type

```
┌─────────────────┐
│  AtomMintSpec   │
│   (Input)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validators     │
│  (Validation)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AtomMintEngine │
│  (Orchestration)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐ ┌──────────┐
│Agent   │ │ Scanner  │
│Generator│ │Generator │
└────────┘ └──────────┘
```

## Example Usage

```typescript
import { runAtomMint } from "atommint";
import { simpleAgentSpec } from "atommint/examples";

// Generate microtools from a spec
const result = await runAtomMint(simpleAgentSpec);
console.log(result.toolsGenerated);
```

## Project Structure

```
atommint/
├── src/
│   ├── index.ts              # CLI entry point + exports
│   ├── core/
│   │   ├── types.ts          # Core AtomMint types
│   │   ├── atomMintEngine.ts # Main engine
│   │   └── validators.ts     # Validation logic
│   ├── generators/
│   │   ├── agentGenerator.ts
│   │   ├── scannerGenerator.ts
│   │   └── sdkGenerator.ts
│   └── examples/
│       ├── simpleAgent.spec.ts
│       ├── scannerDemo.spec.ts
│       └── sdkModuleDemo.spec.ts
├── docs/
│   ├── overview.md
│   ├── architecture.md
│   └── roadmap.md
└── package.json
```

## Documentation

- [Overview](./docs/overview.md) - Concept and vision
- [Architecture](./docs/architecture.md) - Technical architecture details
- [Roadmap](./docs/roadmap.md) - Future development plans

## Development

This is a foundational v0.1 release. The current implementation:

- ✅ Strongly-typed spec system
- ✅ Validation pipeline
- ✅ Generator scaffolding for all three tool types
- ✅ CLI demo interface
- ⏳ File writing (coming in v0.2)
- ⏳ Solana integration (coming in v0.3)

## License

MIT

