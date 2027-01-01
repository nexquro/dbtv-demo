# dbtv demo

**[Open the Jaffle Shop catalog](https://nexquro.github.io/dbtv-demo/)** and search for `orders` to see matching models, sources and metrics.

To trace a column, open the [orders graph](https://nexquro.github.io/dbtv-demo/#lineage?focus=model.jaffle_shop.fct_orders). Expand `fct_orders` if needed and select `order_id`. Choose **Full trace** and then **SQL evidence** to see where `id` becomes `order_id`.

Visit [dbtv](https://github.com/dingo4dev/dbtv) for installation instructions, source code and issue reports.

## Updating the demo

The [Pages workflow](.github/workflows/pages.yml) builds a single HTML file from a pinned dbtv release and its public Jaffle Shop sample. It needs no warehouse credentials.

To update the demo, change the checkout `ref` and version comment to match a verified [dbtv release](https://github.com/dingo4dev/dbtv/releases). Pushing the workflow change to `main` runs the tests, builds the sample and deploys it. Use [Run workflow](https://github.com/nexquro/dbtv-demo/actions/workflows/pages.yml) to redeploy the same version.
