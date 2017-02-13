## mapboxgl

#### glBearing (`Object`)
```javascript
var glBearing = {
   value: Number,
   eventData: Object
};
```

```html
<mapboxgl gl-bearing="glBearing"></mapboxgl>
```

#### glCenter (`LngLatLike` or `Object`)
```html
<mapboxgl gl-center="[-2, 41]"></mapboxgl>

<mapboxgl gl-style="{ lat: 41, lng: -2 }"></mapboxgl>

<mapboxgl gl-style="{ autodiscover: true }"></mapboxgl>
```

#### glClasses (`Object`)
```javascript
var glClasses = {
   classes: Array<String>,
   options: StyleOptions
};
```

```html
<mapboxgl gl-classes="glClasses"></mapboxgl>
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
   geocoder: {
      enabled: true | false,
      options: {} // Geocoder control options --> https://github.com/mapbox/mapbox-gl-geocoder/blob/master/API.md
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
      options: {}, // Custom control options
      events: ['event1', 'event2', 'event3'], // Custom control events
      listenInMap: true | false // If true, custom control events listen in mapbox gl map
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

#### glGeojson (`Object`) DEPRECATED
```javascript
var glGeojson = {
   sources: [
      {
         id: String,
         type: 'vector' | 'raster' | 'geojson' | 'image' | 'video',
         data: URL String | GeoJSON,
         maxzoom: Number,
         buffer: Number,
         tolerance: Number,
         cluster: boolean,
         clusterRadius: Number,
         clusterMaxZoom: Number
      }
   ],
   layers: [
      {
         id: String,
         type: 'fill' | 'line' | 'symbol' | 'circle' | 'fill-extrusion' | 'raster' | 'background',
         metadata: Object,
         ref: String,
         source: String,
         source-layer: String,
         minzoom: Number,
         maxzoom: Number,
         filter: FilterObject,
         layout: LayoutObject,
         paint: PaintObject,
         paint.*: PaintObject,
         before: String,
         popup: {
            enabled: true | false,
            options: PopupOptionsObject,
            message: String
         }
      }
   ]
};
```

```html
var glGeojson = {
   layers: [
      {
         // ...
         popup: {
            enabled: true,
            message: '<popup-directive></popup-directive>',
            getScope: function () {
               return $scope;
            }
         }
         // ...
      }
   ]
...
};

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

#### glLayers (`Object` or `Array<Object>`)
```javascript
var glLayers = {
   id: String,
   type: 'fill' | 'line' | 'symbol' | 'circle' | 'fill-extrusion' | 'raster' | 'background',
   metadata: Object,
   ref: String,
   source: String,
   source-layer: String,
   minzoom: Number,
   maxzoom: Number,
   filter: FilterObject,
   layout: LayoutObject,
   paint: PaintObject,
   paint.*: PaintObject,
   before: String,
   popup: {
      enabled: true | false,
      onClick: {
         options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
         message: String,
         getScope: Function, // Default $rootScope
         onClose: function (event, popupClosed) {
            // ...
         }
      },
      onMouseover: {
         options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
         message: String,
         getScope: Function, // Default $rootScope
         onClose: function (event, popupClosed) {
            // ...
         }
      }
   },
   animation: {
      enabled: true | false,
      animationData: Object,
      animationFunction: function (map, layerId, animationData, timestamp) {
         // ...
      }
   }
};
```

```html
<mapboxgl gl-layers="glLayers"></mapboxgl>
```

#### glLights (`Object`)
```javascript
var glLights = {
   options: {
      anchor: 'map' | 'viewport',
      position: Array<Number>,
      color: Color, // Color -> https://www.mapbox.com/mapbox-gl-style-spec/#types-color
      intensity: Number
   },
   lightOptions: Object
};
```

```html
<mapboxgl gl-lights="glLights"></mapboxgl>
```

#### glMarkers (`Object` or `Array<Object>`)
```javascript
var glMarkers = {
   coordinates: LngLatLike,
   element: DOMElement,
   options: {}, // Optional --> https://www.mapbox.com/mapbox-gl-js/api/#Marker
   popup: {
      enabled: true | false,
      onClick: {
         options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
         message: String,
         getScope: Function, // Default $rootScope
         onClose: function (event, popupClosed) {
            // ...
         }
      },
      onMouseover: {
         options: {}, // Popup options --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
         message: String,
         getScope: Function, // Default $rootScope
         onClose: function (event, popupClosed) {
            // ...
         }
      }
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

#### glPitch (`Object`)
```javascript
var glPitch = {
   value: Number,
   eventData: Object
};
```

```html
<mapboxgl gl-pitch="glPitch"></mapboxgl>
```

#### glPopups (`Object` or `Array<Object>`)
```javascript
var glPopups = {
   coordinates: LngLatLike,
   html: String,
   options: {}, // Optional --> https://www.mapbox.com/mapbox-gl-js/api/#Popup
   getScope: Function, // Default $rootScope
   onClose: function (event, popupClosed) {
      // ...
   }
};
```

```html
<mapboxgl gl-popups="glPopups"></mapboxgl>
```

#### glSources (`Object` or `Array<Object>`)
```javascript
var glSources = {
   id: String,
   type: 'vector' | 'raster' | 'geojson' | 'image' | 'video',
   data: URL String | GeoJSON,
   maxzoom: Number,
   buffer: Number,
   tolerance: Number,
   cluster: boolean,
   clusterRadius: Number,
   clusterMaxZoom: Number
};
```

```javascript
// Animation by Feature

glSources = {
   //...
   data: {
      type: 'FeatureCollection',
      features: [
         {
            //...
            animation: {
               enabled: true || false,
               animationData: Object, // Object with everything you want
               animationFunction: function (map, sourceId, featureId, feature, animationData, deltaTime, end) {
                  //...
                  // end -> function to indicate the end of animation
               }
            }
            //...
         }
      ]
   }
   //...
};
```

```html
<mapboxgl gl-sources="glSources"></mapboxgl>
```

#### glStyle (`String`)
```html
<mapboxgl gl-style="'mapbox://styles/mapbox/streets-v9'"></mapboxgl>
```

#### glZoom (`Object`)
```javascript
var glZoom = {
   value: Number,
   eventData: Object
};
```

```html
<mapboxgl gl-zoom="glZoom"></mapboxgl>
```