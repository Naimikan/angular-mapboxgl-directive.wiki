## Installation

NPM
```shell
npm install angular-mapboxgl-directive --save
```

Bower
```shell
bower install angular-mapboxgl-directive --save
```

## Get Started

Include files in your `index.html`:
```html
<script src="angular-mapboxgl-directive.min.js"></script>
```

Add `mapboxgl-directive` module in your AngularJS project:
```javascript
var app = angular.module('YourProject', ['mapboxgl-directive']);
```

## Usage

```html
<mapboxgl></mapboxgl>
```
or
```html
<div mapboxgl></div>
```

## Attributes

#### Width (`Number` or `String`)

```html
<mapboxgl width="500"></mapboxgl>

<mapboxgl width="500px"></mapboxgl>
```

#### Height (`Number` or `String`)

```html
<mapboxgl height="500"></mapboxgl>

<mapboxgl height="500px"></mapboxgl>
```

#### Language (`String`)
Options: `en`, `es`, `fr`, `de`, `ru`, `zh`

```html
<mapboxgl language="es"></mapboxgl>
```

#### isInteractive (`Boolean`)
Enable or disable map interactions

```html
<mapboxgl is-interactive="false"></mapboxgl>
```

#### accessToken (`String`) Optional
```html
<mapboxgl access-token="<YOUR_MAPBOXGL_TOKEN>"></mapboxgl>
```

#### glBearing (`Number`)
```html
<mapboxgl gl-bearing="20"></mapboxgl>
```

#### glCenter (`LngLatLike` or `Object`)
```html
<mapboxgl gl-center="[-2, 41]"></mapboxgl>

<mapboxgl gl-style="{ lat: 41, lng: -2 }"></mapboxgl>
```

#### glClasses (`Array<String>`)
```html
<mapboxgl gl-classes="['class1', 'class2', 'class3']"></mapboxgl>
```

#### glControls (`Object`)
```javascript
var glControls = {
   navigation: {
      enabled: true | false,
      options: {} // Navigation control options --> https://www.mapbox.com/mapbox-gl-js/api/#Navigation
   },
   scale: {
      enabled: true | false,
      options: {} // Scale control options --> https://www.mapbox.com/mapbox-gl-js/api/#Scale
   },
   attribution: {
      enabled: true | false,
      options: {} // Attribution control options --> https://www.mapbox.com/mapbox-gl-js/api/#Attribution
   },
   geolocate: {
      enabled: true | false,
      options: {} // Geolocate control options --> https://www.mapbox.com/mapbox-gl-js/api/#Geolocate
   },
   directions: {
      enabled: true | false,
      options: {} // Directions control options --> https://github.com/mapbox/mapbox-gl-directions/blob/master/API.md#mapboxgldirections
   },
   draw: {
      enabled: true | false,
      options: {} // Draw control options -> https://github.com/mapbox/mapbox-gl-draw/blob/master/API.md#options
   }
};

// Custom Controls
function CustomControl (options) {
   // ...
}

CustomControl.prototype = mapboxgl.util.inherit(mapboxgl.Control, {
   // ...
});

glControls.custom = [
   {
      constructor: CustomControl,
      name: 'CustomControl1',
      options: {} // Custom control options
   }
];
```

```html
<mapboxgl gl-controls="glControls"></mapboxgl>
```

#### glFilter (`Object` or `Array<Object>`)
```javascript
var glFilter = {
   layerId: 'layer1',
   filter: ['==', 'name', 'USA']
};
```

```html
<mapboxgl gl-filter="glFilter"></mapboxgl>
```

#### glGeojson (`Object` or `Array<Object>`)
```javascript
var glGeojson = {
   type: 'line' | 'polygon' | 'circle',
   source: {
      data: '<URL TO DATA>' // optional
   },
   coordinates: LngLatLike,
   properties: {}, // Optional
   maxzoom: Number, // Optional
   buffer: Number, // Optional
   tolerance: Number, // Optional
   cluster: Boolean, // Optional
   clusterRadius: Number, // Optional
   clusterMaxZoom: Number, // Optional
   layer: {
      before: String, // Optional --> The ID of an existing layer to insert the new layer before. If this argument is omitted, the layer will be appended to the end of the layers array.
      ref: String, // Optional
      'source-layer': String, // Optional
      minzoom: Number, // Optional
      maxzoom: Number, // Optional
      interactive: Boolean, // Optional
      filter: Filter, // Optional --> https://www.mapbox.com/mapbox-gl-style-spec/#types-filter
      layout: Layout, // Optional --> https://www.mapbox.com/mapbox-gl-style-spec/#types-layout
      paint: Paint // Optional --> https://www.mapbox.com/mapbox-gl-style-spec/#types-paint
   },
   popup: {
      enabled: true | false,
      options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
      message: String
   }
};
```

```html
<mapboxgl gl-geojson="glGeojson"></mapboxgl>
```

#### glHandlers (`Object`)
```javascript
var glHandlers = {
   scrollZoom: true | false,
   boxZoom: true | false,
   dragRotate: true | false,
   dragPan: true | false,
   keyboard: true | false,
   doubleClickZoom: true | false,
   touchZoomRotate: true | false
};
```

```html
<mapboxgl gl-handlers="glHandlers"></mapboxgl>
```



#### glStyle (`String`)
```html
<mapboxgl gl-style="'mapbox://styles/mapbox/streets-v9'"></mapboxgl>
```

#### gl