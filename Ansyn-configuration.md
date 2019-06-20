With the ansyn config we can change the look of our app and some of the logic

# The config object
<big><pre>
{
"casesConfig": {
<span>    </span>"defaultCase": [see defaultCase config](#default-case-config)
},
"layersManagerConfig": {
<span>    </span>"scheme": define if the app loads the static layers
},
"overlaysConfig": {
 <span>    </span>"limit": the maximum number of overlays to fetch,
 <span>    </span>"sourceTypeNotice": {
<span>    </span><span>    </span>"Source_Name": {
<span>    </span><span>    </span><span>    </span>"Default": optionally supply a title to show when open overlay from source_name,
<span>    </span><span>    </span><span>    </span>"sensor_name": optionally supply a title to show when open overlay from sensor_name and source_name
<span>    </span><span>    </span>}
<span>    </span> }
},
"mapFacadeConfig":[see MapFacadeConfig](#map-facade-config),
"filtersConfig": {
<span>    </span>"shortFilterListLength": number of items before you need to click show more,
<span>    </span>filters: list of [filter object](#filter-object)
},
"coreConfig": {
<span>    </span>"translation": {
<span>    </span><span>    </span>"default": dictionary of word to translate on the app
<span>    </span>},
<span>    </span>"isFooterCollapsible": if true the status bar could be minimize,
<span>    </span>"enable3D": if true a cesium map be active.
},
"menuConfig": {
<span>    </span>"path": path for your app logo,
<span>    </span>"color": text color for mode if exist,
<span>    </span>"background": background color for mode if exist ,
<span>    </span>"mode": string to be shown above the github icon,
<span>    </span>"forkMe":{
<span>    </span><span>    </span>"href": link for your github repo
<span>    </span>}
}
}
</pre></big>
# default case config

# map facade config

# filter object