# dbtv demo

**[Open the Jaffle Shop catalog](https://nexquro.github.io/dbtv-demo/)** and search for `orders` to see matching models, sources and metrics.

To trace a column, open the [orders graph](https://nexquro.github.io/dbtv-demo/#lineage?focus=model.jaffle_shop.fct_orders). Expand `fct_orders` if needed and select `order_id`. Choose **Full trace** and then **SQL evidence** to see where `id` becomes `order_id`.

Visit [dbtv](https://github.com/dingo4dev/dbtv) for installation instructions, source code and issue reports.

## Updating the demo

When a new stable [dbtv release](https://github.com/dingo4dev/dbtv/releases) is published, dbtv updates [the release tag and commit](dbtv-release.json) here. This includes documentation post-releases. Drafts, prereleases and older versions leave the demo unchanged.

The [Pages workflow](.github/workflows/pages.yml) checks the tag against the published release, runs the tests and builds one HTML file with the public Jaffle Shop sample. The previous demo stays live if a check fails. See [deployment runs](https://github.com/nexquro/dbtv-demo/actions/workflows/pages.yml) for the deployed version and use **Run workflow** to retry the current pin.
