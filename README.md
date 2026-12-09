# AI-Fi Web Client

This is the historical reconstruction record for the browser-facing node of AI-Fi. The guide assigns that node a frontend connected to a separate Server API.

[Read the web client section](RECONSTRUCTION.md#5-web-client) · [Server API archive](https://github.com/kunleulysses/aifi-server-api)

### Repository contents

The tracked reconstruction guide identifies the web host and its dependency on the API. The frontend package manifest, source tree and build configuration are absent from this snapshot. The development-server command in the guide applies to a recovered frontend checkout.

A clone can list the application inputs alongside the guide.

```sh
git ls-files -- RECONSTRUCTION.md package.json 'src/**' 'vite.config.*'
```

The original guide is the sole matching file in the documented revision.
