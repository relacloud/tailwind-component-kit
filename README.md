# DesignOS Tailwind Component Kit

A source-first reference kit for building framework-neutral Tailwind components with DesignOS. This repository keeps the canonical component sources and manifests separate from the editor demo and runtime example apps, so kit builders can study the structure and adapt it for their own design systems.

## What is in the kit

- Canonical Mitosis `.lite.tsx` component sources under `src/tailwind/`.
- DesignOS component manifests beside the sources, plus the kit, design, and compiler-project manifests at the repository root.
- A TypeScript registry in `src/registry.ts` for the authoring application.
- Tailwind runtime CSS and a starter page/design manifest.

The `.lite.tsx` files are the framework-neutral source of truth. React, Vue, and Blade runtime components are generated from these sources by the DesignOS compiler; handwritten framework-specific preview components are not part of this kit.

## Relationship to the example applications

The [DesignOS Tailwind Examples](https://github.com/relacloud/designos-tailwind-example) repository contains the editor/authoring app and independently runnable React, Vue, and Laravel consumers. It checks out this repository as the `packages/tailwind-kit` Git submodule. The authoring app owns compilation, while runtime consumers use generated artifacts with their own renderers.

To work with the full example workspace, clone it with the kit submodule:

```bash
git clone --recurse-submodules https://github.com/relacloud/designos-tailwind-example.git
cd designos-tailwind-example
pnpm install
```

The standalone kit's **Kit contract** GitHub Actions workflow validates the kit on pushes and pull requests.

Compile target artifacts from the example workspace:

```bash
pnpm --filter tailwind-designos compile:react
pnpm --filter tailwind-designos compile:vue
pnpm --filter tailwind-designos compile:blade
```

The compiler writes to `packages/tailwind-kit/dist/designos/<target>/`. Copy the selected output into the corresponding runtime example's documented generated-artifact directory. The runtime examples do not import kit source or run the compiler during their own builds.

## Install as an npm dependency

The source kit is distributed as `@designos/tailwind-kit`:

```bash
npm install @designos/tailwind-kit
```

The package includes the framework-neutral `.lite.tsx` sources, component manifests, design and kit manifests, registry source, and Tailwind runtime CSS. It does not include framework-specific compiled output; consumers should compile the sources for their chosen runtime with DesignOS.
