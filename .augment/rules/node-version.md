# Node.js Version Rules

## Required Version

This project uses the latest stable Node, which runs TypeScript natively (no transpilation needed).

## Native TypeScript Execution

- Run TypeScript directly: `node --conditions=auggie-dev src/index.ts`
- Node strips types only: no `enum`, namespaces or parameter properties (`erasableSyntaxOnly` enforces this)
- No `tsx` or `ts-node` required
- Subpath imports require `--conditions` flag in some contexts

## Package.json Configuration

```json
{
  "type": "module",
  "imports": {
    "#config": "./src/config.ts",
    "#services/*": "./src/services/*.ts",
    "#handlers/*": "./src/handlers/*.ts"
  }
}
```

## Build Configuration

For production builds, use `tsup` with the `auggie-dev` condition to resolve custom subpath imports defined in `package.json`:

```typescript
// tsup.config.ts
export default defineConfig({
  esbuildOptions(options) {
    options.conditions = ['auggie-dev'];
  },
});
```

This condition maps to the `imports` field in `package.json` for proper module resolution during bundling.
