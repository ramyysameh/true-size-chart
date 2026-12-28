# True: Size Chart

A Shopify app that adds a size finder to product pages. A shopper sets their height and weight, picks a body shape and a preferred fit, and gets one recommended size with how it fits at the chest, waist and hips.

## What it does

**For shoppers**
- A size finder that recommends one size and can add it to the bag.
- A classic size chart tab in cm or inches, with how-to-measure notes.
- Measurements stay in the shopper's own browser.

**For merchants**
- Size charts from garment templates, or pasted from a spreadsheet.
- Assignment rules by product, collection, type, vendor or tag.
- A check that finds variants whose sizes don't match the chart.
- Anonymous counts of finder opens, completions and add-to-bag.

## Built with

TypeScript, React Router 7, Prisma, PostgreSQL, Shopify theme app extensions and Vitest. Hosted on Vercel.

## Project layout

| Path | Contents |
|---|---|
| `app/` | Embedded merchant admin, webhooks and scheduled jobs |
| `packages/engine/` | The size recommendation logic, separate from the UI |
| `packages/storefront/` | The shopper-facing size finder |
| `extensions/true-size-chart/` | Theme app extension that puts the finder on the storefront |
| `prisma/` | Database schema and migrations |

## Run it locally

You need Node.js 22.12 or later, the [Shopify CLI](https://shopify.dev/docs/apps/tools/cli), a Shopify development store and a PostgreSQL database.

```bash
npm install
npm run config:link   # link to an app in your Shopify Partner account
npm run setup         # create the database tables
npm run dev           # press P to open the app in your store
```

To see the finder, open the theme editor with App embeds on, switch on **True: Size Chart**, and add the **Find my size** block to the product template. You need both: the embed loads the finder and the block shows the button.

`npm run dev` and `npm run deploy` rebuild the storefront bundle first. The generated files in `extensions/true-size-chart` are committed.

## Checks

| Command | What it checks |
|---|---|
| `npm run test:engine` | Size recommendation logic |
| `npm run test:storefront` | Size finder |
| `npm run test:app` | Merchant app |
| `npm run typecheck` | TypeScript |
| `npm run lint` | ESLint |
| `shopify theme check --path extensions/true-size-chart` | Liquid |

Started from Shopify's [React Router app template](https://github.com/Shopify/shopify-app-template-react-router), whose README covers the framework details.
