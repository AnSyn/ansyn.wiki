# Install
```bash
npm i @ansyn/ansyn
```
The `@ansyn/ansyn` package, provide us the `AnsynApi` service that we could be inject to our app.

# AnsynApi
The ansynApi comes with numerous functions for manipulate our map

## AnsynApi functions

* `changeMapLayout(layout)` - change the layout of the maps, `layout` could be one of the follow: `layout1`,`layout2`,`layout3`,`layout4`,`layout5`,`layout6`

* `setAnnotations(features)` - draw the annotations on the map, `features` is the same as the [Annotation Features]()

* `deleteAllAnnotations()` - clear all the annotations from the map.

* `setOverlays(overlays)` - put the overlays on the timeline status bar. `overlays` is an array of overlay
* `displayOverlay(overlay)` - display the overlay on the map.
  * overlay is an object with follow [schema]()
* `setMapPositionByRadius(point, radius, search)` - set the position of the map to `point` with `radius`
  * `point` - object, { type: 'point' , coordinates: [`longitude`, `latitude`] }
  * `radius` - number, the radius in meters.
  * `search` - boolean, if true the app search overlays in the position.

* `getOverlayData(mapId)` - return the overlay data currently display on the map with the mapId, if `mapId` is not provide the active map is the default value.

* `collapseFooter(collapse)` - minimize the timeline-status-bar, `collapse` is a boolean value.

* `setMapPositionByRect(rect)` - set the map position to the follow rect, `rect` as an polygon object 
{type: 'polygon', coordinates: [ array of [`longitude`, `latitude`] }

* `setRotation(degree, mapId)` - rotate the map by degree, degree is a number between 0-360, if `mapId` is not provide the active map is the default value.


