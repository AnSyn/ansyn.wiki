The annotation *features* object is basically a [GeoJson FeatureCollection](http://wiki.geojson.org/GeoJSON_draft_version_6#FeatureCollection) object,
with the following specific properties for each feature:
1. id: `string`, the id of the annotation.
2. style: `object`, the style of the annotation. see (annotation style)(#Annotation-style) for more details. 
3. showMeasures: `boolean`, if true the annotation measures are shown.
4. showLabel: `boolean` if true the annotation label are shown.
5. label: `string` the annotation label.
6. mode: `string` one of the following: `Point`, `LineString`, `Polygon`, `Circle`, `Rectangle`, `Arrow`.
7. icon: `string` link for an image icon shown in the center of the annotation.
8. undeletable: `boolean` if true the annotation could not be delete(through the context menu)