---
title: Share Code in a Monorepo
sidebar_label: Monorepos
description: How to use code from other folders or packages in a monorepo in a Stencil component library
slug: /monorepos
---

# Share Code in a Monorepo

A Stencil project in a monorepo often needs code that lives outside it, such as design tokens, utility functions, or types shared with an app. Stencil supports two ways to use that code:

- **Import it as a package.** The shared code is its own workspace package, with its own build, and the Stencil project lists it as a dependency.
- **Import its source.** The Stencil project imports the shared `.ts` files directly, with a relative path or a `tsconfig.json` path alias.

Both ways bundle the shared code into [`loader-bundle`](../../output-targets/main/loader-bundle.md) and [`standalone`](../../output-targets/main/standalone.md). They differ in what the [`collection`](../../output-targets/supporting/collection.md) and `dist/types` output contain, and so in what you publish.

## Import the shared code as a package

Use this way when the shared code is useful on its own, or when other packages in the monorepo already depend on it.

1. Give the shared code its own `package.json`, with a build that outputs JavaScript and `.d.ts` files.
2. Add the shared package to the Stencil project's `dependencies`. For example, with pnpm workspaces:

	```json title="package.json"
	{
		"dependencies": {
			"@acme/shared": "workspace:*"
		}
	}
	```

3. Import it by its package name:

	```tsx
	import { formatGreeting } from '@acme/shared';
	```

The `collection` and `dist/types` output keep `import ... from '@acme/shared'`. Publish `@acme/shared` along with your component library, so that consumers can install it.

## Import the shared source directly

Use this way when the shared code has no build of its own, or you don't want to publish it as a separate package. Take this layout:

```text
my-monorepo/
├── shared/
│   └── format.ts
└── packages/
    └── components/
        ├── src/
        ├── stencil.config.ts
        └── tsconfig.json
```

1. In the Stencil project's `tsconfig.json`, set `rootDir` to a folder that contains both projects:

	```json title="packages/components/tsconfig.json"
	{
		"compilerOptions": {
			"rootDir": "../..",
			"paths": {
				"@shared/*": ["../../shared/*"]
			}
		},
		"include": ["src"]
	}
	```

	The shared folder doesn't need to be in `include`. TypeScript compiles the shared files that your components import.

	The `paths` alias is optional. Without it, import the files with a relative path, such as `../../../../../shared/format`.

2. Import the shared code:

	```tsx
	import { formatGreeting } from '@shared/format';
	```

3. To rebuild in watch mode when a shared file changes, add the shared folder to [`watchExternalDirs`](../../config/01-overview.md#watchexternaldirs):

	```tsx title="stencil.config.ts"
	export const config: Config = {
		watchExternalDirs: ['../../shared'],
	};
	```

If `rootDir` doesn't contain the shared folder, the build fails with TypeScript error `TS6059`, which says that a file is not under `rootDir`.

Stencil copies the shared modules into the `collection` and `dist/types` output, under an `_external/` folder. The folders inside `_external/` repeat each file's path relative to `rootDir`, so `shared/format.ts` becomes `dist/collection/_external/shared/format.js` and `dist/types/_external/shared/format.d.ts`. Stencil rewrites the imports that point at these files, so the output works without the shared folder. Files in `srcDir` keep their usual place in the output.

Component styles work the same way. A `styleUrls` entry that points into the shared folder is copied to `dist/collection/_external/`.
