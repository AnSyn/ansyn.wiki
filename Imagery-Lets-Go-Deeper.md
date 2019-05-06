# Imagery Module
Let's give a look on the imagery module we import inside our app.module
```typescript
ImageryModule.provide({
      maps: [OpenLayersMap],
      mapSourceProviders: [OpenLayerOSMSourceProvider],
      plugins: [AnnotationsVisualizer]
    })
```
Now we can use the `ansyn-imagery-view` tag, to show a map in our web app.
This module include 3 metadata:
1. [ maps ](https://github.com/AnSyn/ansyn/wiki/Imagery-Maps) - tell our `Imagery module` in which map to use.
2. [ mapSourceProviders](https://github.com/AnSyn/ansyn/wiki/Imagery-mapSourceProviders)  - tell our `Imagery module` which provider to use.
3. [ plugins](https://github.com/AnSyn/ansyn/wiki/Imagery-plugins)- provide our map plugins to use.

# Maps
define the Map container our web app will use.<br>
`@ansyn/ol` give us an Imagery map based on Open Layers maps.

# MapSourceProviders
 define the map source for display the world map
`@ansyn/ol` provide us number of sources:
1. `BING`
2. `OSM`

# Plugins
define the plugins we can use with our map.<br>
`@ansyn/ol` provide us an AnnotationsVisualizer plugin for draw annotations on the map.