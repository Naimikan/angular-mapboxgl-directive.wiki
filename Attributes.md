## mapboxgl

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

#### showCollisionBoxes (`Boolean`) Optional
```html
<mapboxgl show-collision-boxes="true"></mapboxgl>
```

#### showTileBoundaries (`Boolean`) Optional
```html
<mapboxgl show-tile-boundaries="true"></mapboxgl>
```

#### repaint (`Boolean`) Optional
```html
<mapboxgl repaint="true"></mapboxgl>
```

#### renderWorldCopies (`Boolean`) Optional
```html
<mapboxgl render-world-copies="true"></mapboxgl>
```

#### rtlEnabled (`Boolean`) Optional
```html
<mapboxgl rtl-enabled="true"></mapboxgl>
```

## mapboxglCompare

#### compareSettings (`Object`) Optional
```javascript
var compareSettings = {
   mousemove: true | false
};
```

```html
<div mapboxgl-compare compare-settings="compareSettings">
   // ...
</div>
```