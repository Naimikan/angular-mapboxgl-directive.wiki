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

#### glStyle (`String`)
```html
<mapboxgl gl-style="'mapbox://styles/mapbox/streets-v9'"></mapboxgl>
```

#### glCenter (`LngLatLike` or `Object`)
```html
<mapboxgl gl-center="[-2, 41]"></mapboxgl>

<mapboxgl gl-style="{ lat: 41, lng: -2 }"></mapboxgl>
```