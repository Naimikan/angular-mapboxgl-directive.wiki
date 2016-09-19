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

#### accessToken (`String`) Optional
```html
<mapboxgl access-token="<YOUR_MAPBOXGL_TOKEN>"></mapboxgl>
```

#### persistentGeojson (`Boolean`) Optional
```html
<mapboxgl persistent-geojson="true"></mapboxgl>
```

#### persistentImage (`Boolean`) Optional
```html
<mapboxgl persistent-image="true"></mapboxgl>
```

#### hash (`Boolean`) Optional
```html
<mapboxgl hash="true"></mapboxgl>
```

#### bearingSnap (`Number`) Optional
```html
<mapboxgl bearing-snap="6"></mapboxgl>
```

#### failIfMajorPerformanceCaveat (`Boolean`) Optional
```html
<mapboxgl fail-if-major-performance-caveat="true"></mapboxgl>
```

#### preserveDrawingBuffer (`Boolean`) Optional
```html
<mapboxgl preserve-drawing-buffer="true"></mapboxgl>
```

#### trackResize (`Boolean`) Optional
```html
<mapboxgl track-resize="true"></mapboxgl>
```

## Directives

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

#### glImage (`Object` or `Array<Object>`)
```javascript
var glImage = {
   url: String,
   coordinates: Array<LngLatLike>,
   layer: {
      layout: Layout, // Optional --> https://www.mapbox.com/mapbox-gl-style-spec/#types-layout
      paint: Paint, // Optional --> https://www.mapbox.com/mapbox-gl-style-spec/#types-paint
   }
};
```

```html
<mapboxgl gl-image="glImage"></mapboxgl>
```

#### glInteractive (`Boolean`)
```html
<mapboxgl gl-interactive="false"></mapboxgl>
```

#### glMarkers (`Object` or `Array<Object>`)
```javascript
var glMarkers = {
   coordinates: LngLatLike,
   element: DOMElement,
   options: {}, // Optional --> https://www.mapbox.com/mapbox-gl-js/api/#Marker
   popup: {
      enabled: true | false,
      options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
      message: String
   }
};
```

```html
<mapboxgl gl-markers="glMarkers"></mapboxgl>
```

#### glMaxBounds (`LngLatBoundsLike`)
```html
<mapboxgl gl-max-bounds="[[-73.9876, 40.7661], [-73.9397, 40.8002]]"></mapboxgl>
```

#### glMaxZoom (`Number`)
```html
<mapboxgl gl-max-zoom="17"></mapboxgl>
```

#### glMinZoom (`Number`)
```html
<mapboxgl gl-min-zoom="2"></mapboxgl>
```

#### glPitch (`Number`)
```html
<mapboxgl gl-pitch="47"></mapboxgl>
```

#### glPopups (`Object` or `Array<Object>`)
```javascript
var glPopups = {
   coordinates: LngLatLike,
   html: String,
   options: {}, // Optional --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
};
```

```html
<mapboxgl gl-popups="glPopups"></mapboxgl>
```

#### glStyle (`String`)
```html
<mapboxgl gl-style="'mapbox://styles/mapbox/streets-v9'"></mapboxgl>
```

#### glZoom (`Number`)
```html
<mapboxgl gl-zoom="12"></mapboxgl>
```

## Events

#### Map Events
`mapboxglMap:webglcontextlost`, `mapboxglMap:webglcontextrestored`, `mapboxglMap:error`, `mapboxglMap:render`, `mapboxglMap:mouseout`, `mapboxglMap:mousedown`, `mapboxglMap:mouseup`, `mapboxglMap:mousemove`, `mapboxglMap:touchstart`, `mapboxglMap:touchend`, `mapboxglMap:touchmove`, `mapboxglMap:touchcancel`, `mapboxglMap:click`, `mapboxglMap:dblclick`, `mapboxglMap:contextmenu`, `mapboxglMap:load`, `mapboxglMap:movestart`, `mapboxglMap:moveend`, `mapboxglMap:move`, `mapboxglMap:zoomend`, `mapboxglMap:zoomstart`, `mapboxglMap:zoom`, `mapboxglMap:boxzoomend`, `mapboxglMap:boxzoomcancel`, `mapboxglMap:boxzoomstart`, `mapboxglMap:rotatestart`, `mapboxglMap:rotateend`, `mapboxglMap:rotate`, `mapboxglMap:dragstart`, `mapboxglMap:drag`, `mapboxglMap:dragend`, `mapboxglMap:pitch`

#### Geolocate Control Events
`mapboxglGeolocate:clear`, `mapboxglGeolocate:loading`, `mapboxglGeolocate:results`, `mapboxglGeolocate:result`, `mapboxglGeolocate:error`

#### Directions Control Events
`mapboxglDirections:clear`, `mapboxglDirections:loading`, `mapboxglDirections:profile`, `mapboxglDirections:origin`, `mapboxglDirections:destination`, `mapboxglDirections:route`, `mapboxglDirections:error`

#### Draw Control Events
`mapboxglDraw:draw.create`, `mapboxglDraw:draw.delete`, `mapboxglDraw:draw.update`, `mapboxglDraw:draw.selectionchange`, `mapboxglDraw:draw.modechange`, `mapboxglDraw:draw.render`