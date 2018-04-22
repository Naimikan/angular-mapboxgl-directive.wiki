## interactiveLayersProvider

```javascript
app.config(['interactiveLayersProvider', function (interactiveLayersProvider) {
   // Set an array of interactiveLayers
   interactiveLayersProvider.setLayers(['layerId1', 'layerId2', 'layerId3']);

   // Add interactive layer to internal array of interactive layers
   interactiveLayersProvider.addLayer('layerId4');
}]);
```