# Formaweave Libraries

Plain TypeScript packages for Node, published under the `@formaweave` scope.
They started inside the Formaweave app and moved here so other apps can use
them. None of them depends on Nuxt or knows about any app.

## Packages

| Package                                         | What it does                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| [`@formaweave/json-store`](packages/json-store) | Named collections of JSON documents, in memory or in one JSON file |
| [`@formaweave/oidc`](packages/oidc)             | OpenID Connect sign-in: the authorization code flow with PKCE      |

Each package's README covers how to install and use it.

## Development

You need Node 24 and pnpm 10. Volta picks both up from `package.json`.

```bash
pnpm install
pnpm build
pnpm typecheck
pnpm test
```

`pnpm build` runs tsdown in each package. It writes ES modules and type
declarations to the package's `dist/` folder, which is the only code a package
publishes. Tests run from source with Vitest, so they don't need a build first.

## Adding a Package

Create `packages/<name>/` with a `package.json`, a `tsconfig.json` that extends
`../../tsconfig.base.json`, and a `tsdown.config.ts` that lists each entry
point. Point `exports` at the built files in `dist/`, and copy the `build`,
`prepublishOnly` and `typecheck` scripts from an existing package. If a
dependency is already used by another package, add it to the catalog in
`pnpm-workspace.yaml` and refer to it as `catalog:`.

## Publishing

Packages publish with restricted access, so you need an npm login with access to
the `@formaweave` scope. `prepublishOnly` builds the package first:

```bash
pnpm --filter @formaweave/oidc publish
```
