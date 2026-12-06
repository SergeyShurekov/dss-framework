# DSS Framework

> Active branch: codex/layout-contract-finalization  
> Purpose: finalize the public Layout contract and prepare the next implementation stage.  
> Base: main at 86d6f67a263c7b1a5e0d6ab825600d10f7b268c5.

DSS Framework is a domain-independent decision-support framework. It transforms structured semantic knowledge and canonical content into Decision Support Documents (DSDs) through explicit, testable boundaries.

The repository is the implementation baseline for DSS Framework Engineering. It follows the frozen Implementation Architecture and keeps semantic ownership, composition, registry resolution and presentation responsibilities separate.

## Architecture

The runtime is organized around this pipeline:

Knowledge and Registry → DSD Engine / Composition → Render Model → Layout and Presentation

The Render Model is the sole public boundary between Composition and Presentation. It preserves the ordered block sequence, block configuration, optional layout assignment, presentation context and traceability required by downstream rendering.

Core responsibilities:

- Type System defines identifiers, references, semantic objects, canonical structured content, composition contracts and Decision Block contracts.
- Registry provides canonical identity and resource resolution without owning semantic meaning.
- Knowledge Engine resolves canonical semantic objects through Registry contracts and read-only indexes.
- DSD Engine implements Composition: it resolves the Knowledge Node, resolves declared Decision Blocks, preserves document order and produces a Render Model.
- Layout and Presentation are downstream responsibilities. They may organize and render already-composed blocks but must not reconstruct Composition or change semantic meaning.

## Repository structure

```text
types/
  primitives.ts       Primitive identifiers, references and structural types
  semantic.ts         Concepts, entities, Knowledge Nodes, DSDs and evidence
  content.ts          Canonical Structured Content contracts
  composition.ts      Render Model, Block Sequence, Layout Assignment and context
  decision-block.ts   Decision Block public contracts
  index.ts             Public type exports

engine/
  registry.ts          Registry contract and private in-memory implementation
  knowledge.ts         Read-only Knowledge Engine
  dsd.ts               DSD Engine / Composition implementation

README.md              Project overview and implementation map
13_Project_State.md     Current operational state (introduced on the active work branch)
package.json            Private package metadata
tsconfig.json           Strict TypeScript compiler configuration
```

## What this branch adds

This branch is a focused continuation of the accepted core implementation. It currently adds:

- 13_Project_State.md, the operational record of the current DSS Framework Engineering state;
- an explicit description of the Layout Contract Finalization stopping point;
- the invariants and continuation sequence that the next Layout implementation must preserve.

The branch is intentionally kept separate from main while the public Layout contract is finalized. No alternative Composition model is introduced.

## Current status

The following core stages are implemented in the repository:

- Type System and public contracts;
- Registry;
- Knowledge Engine;
- DSD Engine / Composition.

The next unfinished boundary is the public Layout contract. The repository does not yet contain a complete Layout Engine, Presentation/Rendering Engine, validation and error contracts, application layer, automated test suite or end-to-end acceptance path.

Layout must preserve these invariants:

1. Render Model remains the sole Composition → Presentation boundary.
2. Layout consumes already-composed block structure.
3. Layout may organize positioning, spacing, grouping, responsive organization and presentation hierarchy.
4. Layout must not change semantic content, create or remove blocks, change block order or redefine block meaning.
5. Internal layout execution structures must not leak into the public contract.

## Development direction

The planned continuation is:

1. Finalize and freeze the public Layout contract.
2. Implement the Layout Engine.
3. Implement Presentation and Rendering against RenderModel.
4. Define the minimum Validation and Error contracts.
5. Assemble and test the complete runtime pipeline.
6. Add the minimum Application layer and an end-to-end acceptance test with a real DSD.

The repository is intentionally private and remains an engineering baseline rather than a published package. Changes should follow the contract-before-implementation rule and must not silently introduce a second composition model.
