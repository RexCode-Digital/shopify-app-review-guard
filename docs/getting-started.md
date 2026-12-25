# Getting started

App Review Guard checks local Shopify app files for review-readiness signals. It
runs offline and does not call Shopify or upload source.

## Run a first check

Use Node.js 22 or later, install the package as a development dependency, and
scan the app root

```sh
npm install --save-dev shopify-app-review-guard
npx shopify-app-review-guard check
```

For a monorepo, select the app directory and choose a report format

```sh
npx shopify-app-review-guard check --path packages/storefront --format markdown
```

Use `npx shopify-app-review-guard --help` to see all options. The command exits
with code 1 when the configured `--fail-on` threshold is met, and code 2 for an
input or scanner error.

## Interpret the report

A `PASS` finding records supported static evidence. `FAIL` and `WARN` findings
are evaluated against the selected failure threshold. `REVIEW` and `UNKNOWN`
need manual verification. Static analysis cannot confirm Partner Dashboard
settings, runtime behaviour, or App Store approval. See the
[limitations](limitations.md) and verify review items in the deployed app.

## Run it in pull requests

Use the released, immutable Action reference in the [Next.js support
guide](nextjs-support.md) or the README example. The Action needs
`contents: read`, does not need Shopify credentials, and defaults to failing
on high severity.
