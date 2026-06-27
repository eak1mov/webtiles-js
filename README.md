# webtiles-js

[![License](https://img.shields.io/github/license/eak1mov/webtiles-js)](https://github.com/eak1mov/webtiles-js/blob/main/LICENSE)
[![GitHub](https://img.shields.io/github/stars/eak1mov/webtiles-js)](https://github.com/eak1mov/webtiles-js)
[![NPM](https://img.shields.io/npm/v/webtiles)](https://www.npmjs.com/package/webtiles)

JavaScript/TypeScript implementation of [WebTiles](https://github.com/eak1mov/webtiles) tile storage format.

## Usage

```js
// https://www.maplibre.org/maplibre-gl-js/docs/API/functions/addProtocol/
maplibregl.addProtocol("webtiles", webtiles.protocols.maplibregl({
    fetchRequest: async (url, headers, signal) =>
        (await fetch(url, { headers, signal })).arrayBuffer()
}));
const map = new maplibregl.Map({
    container: "map",
    style: {
        version: 8,
        sources: {
            example_source: {
                type: "raster",
                // relative path:
                url: "webtiles:///example.wtiles",
                // full path:
                // url: "webtiles:////mycloud.net/my-bucket/example.wtiles",
            },
        },
        layers: [{
            id: "example_layer",
            type: "raster",
            source: "example_source",
        }],
    },
});
```

See [Examples](https://github.com/eak1mov/webtiles-js/tree/main/examples):
```
$ npm run build_examples
```

## Tests

```
$ bazel build testdata
$ npm run test
```
