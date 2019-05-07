# BING
* key: Your Bing Maps Key - you can get one from [here](http://www.bingmapsportal.com/)
* styles: an array of styles, one or more of
`'Road','RoadOnDemand','Aerial','AerialWithLabels','collinsBart','ordnanceSurvey'`

# OSM
not get any config

# ESRI_4326
* attributes: Attributions
* maxZoom: Optional max zoom level.
* projection: the projection to be use.
* tileSize: The tile size used by the tile service.
* baseUrl: URL template. Must include {x}, {y} or {-y}, and {z} placeholders. A {?-?} template pattern, for example subdomain{a-f}.domain.com, may be used instead of defining each one separately in the urls option.
# TileWMS
* layers: array of the layers to fetch from the server
* projection: the projection to be use
* url: the **wms** server url