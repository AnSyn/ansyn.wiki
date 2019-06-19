With the ansyn config we can change the look of our app and some of the logic

# The config object
```typescript
{
"casesConfig": {
  "defaultCase": defaultCaseObject
},
"layersManagerConfig": {
  "scheme": define if the app loads the static layers
},
"overlaysConfig": {
 "limit": the maximum number of overlays to fetch,
 "sourceTypeNotice": {
    "Source_Name": {
      "Default": optionally supply an title to show when open overlay from source_name,
      "sensor_name": optionally supply an title to show when open overlay from sensor_name and source_name
   }
 }
},
"mapFacadeConfig": {
,
},
	"mapProvidersConfig": {},
	"mapSourceProvidersConfig": {},
	"filtersConfig": {},
	"toolsConfig": {},
	"statusBarConfig": {},
	"coreConfig": {},
	"menuConfig": {},
	"visualizersConfig": {},
	"ORIENTATIONS": [],
	"algorithmsConfig": {}
}
```