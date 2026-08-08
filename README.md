# `<capacitor />` ignores `schSize="small"`

## Run

```sh
bun install
bun run build index.circuit.tsx --routing-disabled --schematic-svgs
```

Compare the two capacitor symbols in `dist/index/schematic.svg`, or inspect
the two `schematic_component` records in `dist/index/circuit.json`.

## Expected

The documented `schSize="small"` prop should make C1's schematic symbol
smaller than the otherwise identical C2 symbol.

## Actual

C1 and C2 have identical schematic symbol geometry. `schSize` is accepted by
the TypeScript and Zod props schema but the core capacitor implementation does
not consume it in any rendering phase.
