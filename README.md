# DesignOS Tailwind Component Kit

A source-first set of reusable Tailwind components for DesignOS.

[Live editor demo](https://relacloud.github.io/designos-tailwind-example/) · [Demo App](https://github.com/relacloud/designos-tailwind-example) · [npm package](https://www.npmjs.com/package/@designos/tailwind-kit)

## Install

```bash
npm install @designos/tailwind-kit
```

## Compilation

Install the compiler CLI:

```bash
npm install --save-dev @designos/compiler-cli
```

From your app's project root, compile a target:

```bash
npx designos compile --target react --project-root node_modules/@designos/tailwind-kit
```

Replace `react` with `vue`, `svelte`, or `blade` as needed. Output is written to `dist/tailwind-kit/<target>`.

## Usage

Copy the generated target framework files into your application. Integrate with the corresponding target framework DesignOS renderer and page document data to render the pages.

## Example App

The [DesignOS Tailwind Examples](https://github.com/relacloud/designos-tailwind-example) repository provides the visual editor and React, Vue, and Laravel examples.

## Building your own kit?

Follow the [Build a DesignOS component kit guide](https://github.com/relacloud/design-os/blob/main/docs/guides/building-a-component-kit.md) for the step-by-step workflow. See the [component-kit specification](https://github.com/relacloud/design-os/blob/main/docs/specifications/component-kits.md) for the complete packaging contract.
