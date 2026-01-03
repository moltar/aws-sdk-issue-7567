# AWS SDK JS v3 Issue #7567 Reproduction

Reproduction for [aws-sdk-js-v3#7567](https://github.com/aws/aws-sdk-js-v3/issues/7567)

## Issue

RollupError: "SmithyRpcV2CborProtocol" is not exported by `@smithy/core/cbor.d.ts`, imported by `@aws-sdk/core/dist-types/submodules/protocols/cbor/AwsSmithyRpcV2CborProtocol.d.ts`.

## Steps to Reproduce

1. Clone this repository
2. Install dependencies:
   ```bash
   pnpm install
   ```
3. Run build:
   ```bash
   pnpm build
   ```

## Expected Result

Build succeeds without errors.

## Actual Result

```
RollupError: "SmithyRpcV2CborProtocol" is not exported by "node_modules/.pnpm/@aws-sdk+core@3.946.0/node_modules/@smithy/core/cbor.d.ts", imported by "node_modules/.pnpm/@aws-sdk+core@3.946.0/node_modules/@aws-sdk/core/dist-types/submodules/protocols/cbor/AwsSmithyRpcV2CborProtocol.d.ts".
```

## Key Details

- The `@aws-sdk/client-quicksight` package must be a **devDependency** (not a regular dependency)
- tsup is configured with `dts: { resolve: true }` which triggers type bundling
- This causes Rollup to attempt resolving the type exports, which fails due to the missing export

## Environment

- Node.js: v22.x
- @aws-sdk/client-quicksight: 3.946.0
- tsup: ^8.0.0
