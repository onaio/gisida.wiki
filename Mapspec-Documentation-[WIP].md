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

## detail-view
The `DetailView` is a sidebar component which can be populated by basic information from the joined data of a feature which has been clicked using a unique identifier (`detail-view.UID`). To parse raw data into human readable formats, 

#### detail-view.UID
**(Required)**
The property on the MapBox feature (`feature.properties`) which acts as a unique identifier.

#### detail-view.title
**(Required)** `object` This populates the title element of the detail view component and uses a modular data parsing schema: `spec`.
`title.prop` The property for the title.
`title.mustache` (Optional) The mustache string to be used to parse title.prop.

#### detail-view.sub-title
`object` This populates the sub-title element of the detail view component and uses a modular data parsing schema: `spec`.
`title.prop` (Required) The property for the title.
`title.mustache` The mustache string to be used to parse sub-title.prop.

#### detail-view.basic-info
`array (of objects)` The list of items to populate basic information from joined / feature data.

##### detail-view.basic-info.value
`object` (Required) The text or HTML to be rendered in each `<li>` of the basic-info list using the modular data parsing schema: `spec`.
`value.prop`  Can be a string or an array of properties with nested parsing options.
`value.prop[string]` The single property to check for a given value without parsing.
`value.prop[array]` A list of `value.prop`s (can be strings or parsing objects) which will be iterated over. If `value.join` is undefined, the first truthy property value will be used, otherwise a the whole list will be returned as a string.
`value.join` The string by which to join an array of value properties.
`value.mustache` The mustache string to be used to parse the `value.prop`;

**Example** 
```
var datum = {
  'Site name': 'Bandiradley',
  'Type of site': 'Health Post',
};
var detailView = {
  ...
  'basic-info': [{
    'prop': 'Site name'
  }, {
    'prop': 'Site name',
    'mustache': 'Name: {{Site name}}'
  }, {
    'prop': ['name', 'Site name'],
  }, {
    'prop': ['Site name', Type of site'],
    'join': ' - '
  }]
};
```
* Bandiradley
* Name: Bandiradley
* Bandiradley
* Bandiradley - Health Post

##### detail-view.basic-info.icon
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
