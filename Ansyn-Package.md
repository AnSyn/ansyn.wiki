{::options parse_block_html="true" /}
# Install
```bash
npm i @ansyn/ansyn
```
The `@ansyn/ansyn` package, is the core of our application.
`Ansyn` app comes with a built-in coniguration that we can change in 2 ways:
1. By changing the configuration inside `confd/templates/production.tmpl` file
2. By creating an object that overrides our config and pass it to `fetchConfigProviders` function before the app loading.
<br>[configuration](https://github.com/AnSyn/ansyn/wiki/Ansyn-configuration) that can be changed


# AnsynApi
`Ansyn` provides us with the injectible `AnsynApi` service,
this service provide us a simple way to manipulate the `Ansyn` component.

## AnsynApi functions

* `changeMapLayout(layout)` - change the layout of the maps, `layout` could be one of the follow: 
  * `layout1` - show one map.
  * `layout2` - show 2 maps side by side horizontally.
  * `layout3` - show 2 maps side by side vertically.
  * `layout4` - show 3 maps, one on left and 2 smaller on the right vertically.
  * `layout5` - show 3 maps one on top and 2 smaller on bottom horizontally.
  * `layout6` - show 4 maps.

* `setAnnotations(features)` - draw the annotations on the map. [click here](https://github.com/AnSyn/ansyn/wiki/Annotations-Features) for more details on the features object.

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


