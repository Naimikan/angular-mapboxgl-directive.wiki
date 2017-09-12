## How to listen events
```javascript
$scope.$on('<EVENT_NAME>', function (angularEvent, mapboxglEvent) {
   // ...
});
```

## Events

#### Map Events
`mapboxglMap:resize`, `mapboxglMap:webglcontextlost`, `mapboxglMap:webglcontextrestored`, `mapboxglMap:remove`, `mapboxglMap:contextmenu`, `mapboxglMap:styledata`, `mapboxglMap:data`, `mapboxglMap:error`, `mapboxglMap:moveend`, `mapboxglMap:move`, `mapboxglMap:touchmove`, `mapboxglMap:touchend`, `mapboxglMap:movestart`, `mapboxglMap:touchcancel`, `mapboxglMap:load`, `mapboxglMap:sourcedataloading`, `mapboxglMap:dblclick`, `mapboxglMap:click`, `mapboxglMap:touchstart`, `mapboxglMap:mousemove`, `mapboxglMap:mouseup`, `mapboxglMap:mousedown`, `mapboxglMap:styledataloading`, `mapboxglMap:dataloading`, `mapboxglMap:mouseout`, `mapboxglMap:render`, `mapboxglMap:sourcedata`, `mapboxglMap:zoom`, `mapboxglMap:zoomend`, `mapboxglMap:zoomstart`, `mapboxglMap:boxzoomstart`, `mapboxglMap:boxzoomend`, `mapboxglMap:boxzoomcancel`, `mapboxglMap:rotate`, `mapboxglMap:rotatestart`, `mapboxglMap:rotateend`, `mapboxglMap:drag`, `mapboxglMap:dragstart`, `mapboxglMap:dragend`, `mapboxglMap:pitch`, `mapboxglMap:pitchstart`, `mapboxglMap:pitchend`, `mapboxglMap:styleChanged`, `mapboxglMap:controlsRendered`

#### Geolocate Control Events
`mapboxglGeolocate:geolocate`, `mapboxglGeolocate:error`

#### Directions Control Events
`mapboxglDirections:clear`, `mapboxglDirections:loading`, `mapboxglDirections:profile`, `mapboxglDirections:origin`, `mapboxglDirections:destination`, `mapboxglDirections:route`, `mapboxglDirections:error`

#### Geocoder Control Events
`mapboxglGeocoder:clear`, `mapboxglGeocoder:loading`, `mapboxglGeocoder:results`, `mapboxglGeocoder:result`, `mapboxglGeocoder:error`

#### Draw Control Events
`mapboxglDraw:draw.create`, `mapboxglDraw:draw.delete`, `mapboxglDraw:draw.combine`, `mapboxglDraw:draw.uncombine`, `mapboxglDraw:draw.update`, `mapboxglDraw:draw.selectionchange`, `mapboxglDraw:draw.modechange`, `mapboxglDraw:draw.render`, `mapboxglDraw:draw.actionable`

#### Custom Control Events
`mapboxgl:<CUSTOM_CONTROL_NAME>:<CUSTOM_CONTROL_EVENT_NAME>`