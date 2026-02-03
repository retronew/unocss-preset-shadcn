# unocss-preset-shadcn [![npm version](https://img.shields.io/npm/v/@retronew/unocss-preset-shadcn?color=red&logo=npm)](https://www.npmjs.com/package/@retronew/unocss-preset-shadcn) [![npm downloads](https://img.shields.io/npm/dt/@retronew/unocss-preset-shadcn?color=red&logo=npm)](https://www.npmjs.com/package/@retronew/unocss-preset-shadcn) [![MIT license](https://img.shields.io/github/license/retronew/unocss-preset-shadcn)]() [![GitHub stars](https://img.shields.io/github/stars/retronew/unocss-preset-shadcn?color=blue)](https://github.com/retronew/unocss-preset-shadcn)

A collection of UnoCSS utilities for shadcn/vue

---

## Table of Contents

- [Getting Started](#getting-started)
  - [Installation](#installation)

## Getting Started

### Installation

1. Install the package with `pnpm`:

   ```sh
   pnpm install -D @retronew/unocss-preset-shadcn
   ```

2. Add the preset to your UnoCSS configuration file (typically `uno.config.ts` or similar):

   ```javascript
   import { defineConfig } from 'unocss';
   import { presetShadcn } from '@retronew/unocss-preset-shadcn';

   export default defineConfig({
     presets: [
       presetShadcn(),
       // other presets...
     ],
     // other configurations...
   });
   ```