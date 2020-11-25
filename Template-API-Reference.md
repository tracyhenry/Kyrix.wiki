Here we document the template APIs offered by Kyrix, which enable concise authoring of common visualizations (*__in typically a few 10s of lines of JSON__*). 

Note that SSV APIs are more complicated, and thus are documented in a [separate wiki](https://github.com/tracyhenry/Kyrix/wiki/Kyrix%E2%80%90S-API-Reference). 

# US Choropleth Maps

By passing a JSON specification of a choropleth map into [`Project.addUSMap`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddusmap), you can add a US choropleth map into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. For more details, please refer to the Kyrix API reference. We document how to specify a US choropleth map in JSON down below. An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/USMap/USMap.js). 

* <a name="usmapdb" href="#usmapdb">**`db`**</a>: defines the database in which data (states, counties, stats) is stored. There needs to be a database table in this database for each level (state or county). See [state.table](#usmapstatetable) for more constraints on what this table should contain. 

* <a name="usmapstate" href="#usmapstate">**`state`**</a>: an object which defines the state-level choropleth map, **required**.
  * <a name="usmapstatetable" href="#usmapstatetable">**`table`**</a>: the name of the database table which stores state-level information, **required**. Specifically, this table should have 3 columns: `name` is the string name of a state (must be `name`); `rate` is the statistic variable of interest (e.g. crime rate, name can be something else, specified in [state.column](#usmapstatecolumn)) and `geomstr` is the GeoJSON string of the boundary of a state. The [data for the USMap example](https://www.dropbox.com/s/xi7bhcuxza2a0n9/usmap_new.sql) can be used to construct this table. If you load this SQL dump into Postgres, there will be a table called `state` which has the three columns needed for the [US crime rate choropleth example](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/USMap). To show some other statistics of interest, you just need to join your data with the `name` column to produce another column of stats. 

  * <a name="usmapstatecolumn" href="#usmapstatecolumn">**`column`**</a>: the column in [`state.table`](#usmapstatetable) which corresponds to the statistics of interest, **required**.

  * <a name="usmapstaterange" href="#usmapstaterange">**`range`**</a>: a 2-number array which indicates the range of the statistics of interest, **required**.

  * <a name="usmapstatestep" href="#usmapstatestep">**`step`**</a>:  a number indicating the step used for the choropleth. This is an optional parameter. If unspecified, Kyrix will use a step that evenly partitions [state.range](#usmapstaterange) into [state.colorCount](#usmapstatecolorcount) buckets. 

  * <a name="usmapstatecolorcount" href="#usmapstatecolorcount">**`colorCount`**</a>: an integer (2 to 8) indicating how many colors are desired. This is an optional parameter which defaults to 7. If [state.step](#usmapstatestep) is unspecified, this color count is exact. Otherwise this will be an upper bound. 

* <a name="usmapcounty" href="#usmapcounty">**`county`**</a>: an object which defines the county-level choropleth map and has the same set of fields as [state](#usmapstate). This object is optional. If unspecified, there will only be state-level choropleth. 

* <a name="usmapcolorscheme" href="#usmapcolorscheme">**`colorScheme`**</a>: D3 color scheme used for the choropleth, which should be one of the values allowed [here](https://github.com/tracyhenry/Kyrix/blob/816ef56f27808cab5d11eb77b6bf3655888c5445/compiler/src/template-api/json-schema/USMap.json#L47-L73). This parameter is optional, and defaults to `schemeYlOrRd`. 

* <a name="usmapprojection" href="#usmapprojection">**`projection`**</a>: Geo projection for the map. Two projections are currently supported: `geoAlbersUsa` or `geoMercator`. This parameter is optional and defaults to `geoAlbersUSA`. 

* <a name="usmapstatemapwidth" href="#usmapstatemapwidth">**`stateMapWidth`**</a>: The width of the state map in # of pixels. Optional, defaults to 2,000. 

* <a name="usmapstatemapheight" href="#usmapstatemapheight">**`stateMapHeight`**</a>: The height of the state map in # of pixels. Optional, defaults to 1,000. 

* <a name="usmapzoomfactor" href="#usmapzoomfactor">**`zoomFactor`**</a>: The zoom factor between the state map and the county map. This parameter is optional and defaults to 6. When [county](#usmapcounty) does not exist, this parameter should not exist either. 

* <a name="usmapzoomtype" href="#usmapzoomtype">**`zoomType`**</a>: type of the zoom between the state map and the county map. Can be either `literal`, `jump` or `none`. `none` implies that the two levels are disconnected and that it is the developer's job to connect them up. This parameter is optional and defaults to `literal`. When [county](#usmapcounty) does not exist, this parameter should not exist either. 

* <a name="usmaplegendtitle" href="#usmaplegendtitle">**`legendTitle`**</a>: Title of the color legends, a string with 80 characters maximum. This parameter is optional and defaults to an empty string.

* <a name="usmaptooltipalias" href="#usmaptooltipalias">**`tooltipAlias`**</a>: An alias (e.g. "Crime rate") for "Rate" in the tooltip popovers (shown when the user hovers over states or counties), 20 characters maximum. This parameter is optional and defaults to "Rate". 

# Pie Charts

