# Mapspec Configuration Documentation

## Layers
The layers config tells Gisida how to generate Mabox layers and is an array of key:value where the key is the layer `id` and the value is the actual config.

```
"layer-id": {
	// layer configs
}
```

### label
`string` - The text displayed in the layer selector and map legends.
```
"my-first-layer": {
	"label": "My Very First Layer"
	...
}
```

### type
`string (line|fill|circle|symbol)` - The type of mabox to be generated. (todo - link mapbox layer specs)

### source
`object` - The configuration specifying what data to use in the layer.

#### source.type
`string (geojson|vector)` - Specifies what type of Mapbox layer to generate. **Vector** layers utilize Mapbox tilesets and are good for large datasets (requires `source.layer` and `source.url`). **Geojson** layers load static datasets from local CSV or GEOjson files and requries `source.data`.

__Note - Unlike geojson layers, vector layer sources cannot be fetched or updated locally and must be maintained via Mapbox Studio__

#### source.data
`string|array|number` - Identifies which data sources to use for the layer and are loaded and processed when the layer is enabled for the first time. **String** values reference local files while **number** values will fetch data from the ONA.io forms with matching IDs. **Arrays** can be used to list multiple data sources which will be merged when all data is fetched.

```
"my-geojson-layer": {
	...
	"source": {
		"type": "geojson",
		"data": "data/some-data.geojson"
	}
},
"my-merged-geojson-layer": {
	...
	"source": {
		"type": "geojson",
		"data": [
			"data/some-data.geojson",
			123456,
			"data/some-other-data.csv"
		]
	}
},
"my-vector-layer": {
	...
	"source": {
		"type": "vector",
		...
		"data": "data/some-supplemental-data.csv"
	}
}
```

__Note - Data loaded for vector layers are stored in system memory, not the Mapbox layer source, meaning this data cannot be used in Mapbox expressions for features such as filters or styling. However, data loaded for geojson layers is provided as the layer source when generating the Mabox layer and is thus available to all Mapbox expression features.__

#### source.join
`array` - 

#### source.layer
`string (for vector layers only)` - The layer ID of the tileset hosted on Mapbox.

#### source.url
`string (for vector layers only)` - The layer URL of the tileset hosted on Mapbox.

### property
`string`

### properties
`array (of strings)`

### categories

#### categories.breaks

#### categories.color

#### categories.limit

#### categories.label

### aggregate.type

#### aggregate.filter

#### aggregate.sub-filter

#### aggregate.accepted-filter-values

#### aggregate.accepted-sub-filter-values

#### aggregate.filter-label

#### aggregate.timeseries

##### aggregate.timeseries.type

##### aggregate.timeseries.field

##### aggregate.timeseries.submission-date-field

### feature-detail

#### feature-detail.UID

#### feature-detail.title

#### feature-detail.basic-info

##### feature-detail.basic-info.value

##### feature-detail.basic-info.icon
`string`

`object`

##### feature-detail.basic-info.alt

### labels

#### labels.data

#### labels.label

#### labels.join

#### labels.coordinates

#### labels.minZoom

#### labels.height

#### labels.width

#### labels.offset

### merge-locations
`boolean`

### no-outline

### charts
`boolean`

### visible
`boolean`

### credit
`string`
