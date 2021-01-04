Here we document the template APIs offered by Kyrix, which enable concise authoring of common visualizations (*__in typically a few 10s of lines of JSON__*). 

Note that SSV APIs are more complicated, and thus are documented in a [separate wiki](https://github.com/tracyhenry/Kyrix/wiki/Kyrix%E2%80%90S-API-Reference). 

# US Choropleth Maps

By passing a JSON specification of a choropleth map into [`Project.addUSMap`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddusmap), you can add a US choropleth map into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. 

<p align="center">
<a href="https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/USMap">
<img src="https://media.giphy.com/media/ifY54Kuou1tXooFQTW/giphy.gif" width = "450"/>
</a>
</p>


### Layers and Data Bindings
[`Project.addUSMap`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddusmap) adds/creates new layers on an existing canvas, or a new canvas. For the state-level canvas, the new layers are:
* **Layer 0**. A static legend layer with no data bindings.
* **Layer 1**. The state-level aggregation layer, which consists of colored state boundaries. Each state is bound with four data fields: `bbox_x`, `bbox_y` (centroid of the state), `name` (name of the state) and `rate` (the statistics of interest). 

For the county-level canvas, the new layers are:
* **Layer 0**. A static legend layer with no data bindings.
* **Layer 1**. The state boundary layer. Each state boundary is bound with four data fields `bbox_x`, `bbox_y`, `bbox_w`, `bbox_h` representing the bounding boxes of the state boundary. 
* **Layer 2**. The county-level aggregation layer, which consists of colored county boundaries. Each county is bound with six data fields: `bbox_x`, `bbox_y`, `bbox_w`, `bbox_h` (representing the bounding box of the county boundary), `name` (name of the county) and `rate` (the statistics of interest). 

### JSON Schema
We document how to specify a US choropleth map in JSON down below. The JSON schema is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/template-api/json-schema/USMap.json). An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/USMap/USMap.js). 

* <a name="usmapdb" href="#usmapdb">**`db`**</a>: defines the database in which data (states, counties, stats) is stored. There needs to be a database table in this database for each level (state or county). See [state.table](#usmapstatetable) for more constraints on what this table should contain. 

* <a name="usmapstate" href="#usmapstate">**`state`**</a>: an object which defines the state-level choropleth map, **required**.
  * <a name="usmapstatetable" href="#usmapstatetable">**`table`**</a>: the name of the database table which stores state-level information, **required**. Specifically, this table should have 3 columns: `name` is the string name of a state (must be `name`); `rate` is the statistic variable of interest (e.g. crime rate, name can be something else, specified in [state.column](#usmapstatecolumn)) and `geomstr` is the GeoJSON string of the boundary of a state. The [data for the USMap example](https://www.dropbox.com/s/xi7bhcuxza2a0n9/usmap_new.sql) can be used to construct this table. If you load this SQL dump into Postgres, there will be a table called `state` which has the three columns needed for the [US crime rate choropleth example](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/USMap). To show some other statistics of interest, you just need to join your data with the `name` column to produce another column of stats. 

  * <a name="usmapstatecolumn" href="#usmapstatecolumn">**`column`**</a>: the column in [`state.table`](#usmapstatetable) which corresponds to the statistics of interest, **required**.

  * <a name="usmapstaterange" href="#usmapstaterange">**`range`**</a>: a 2-number array which indicates the range of the statistics of interest, **required**.

  * <a name="usmapstatestep" href="#usmapstatestep">**`step`**</a>:  a number indicating the step used for the choropleth. This is an optional field. If unspecified, Kyrix will use a step that evenly partitions [state.range](#usmapstaterange) into [state.colorCount](#usmapstatecolorcount) buckets. 

  * <a name="usmapstatecolorcount" href="#usmapstatecolorcount">**`colorCount`**</a>: an integer (2 to 8) indicating how many colors are desired. This is an optional field which defaults to 7. If [state.step](#usmapstatestep) is unspecified, this color count is exact. Otherwise this will be an upper bound. 

* <a name="usmapcounty" href="#usmapcounty">**`county`**</a>: an object which defines the county-level choropleth map and has the same set of fields as [state](#usmapstate). This object is optional. If unspecified, there will only be state-level choropleth. 

* <a name="usmapcolorscheme" href="#usmapcolorscheme">**`colorScheme`**</a>: D3 color scheme used for the choropleth, which should be one of the values allowed [here](https://github.com/tracyhenry/Kyrix/blob/816ef56f27808cab5d11eb77b6bf3655888c5445/compiler/src/template-api/json-schema/USMap.json#L47-L73). This field is optional, and defaults to `schemeYlOrRd`. 

* <a name="usmapprojection" href="#usmapprojection">**`projection`**</a>: Geo projection for the map. Two projections are currently supported: `geoAlbersUsa` or `geoMercator`. This field is optional and defaults to `geoAlbersUSA`. 

* <a name="usmapstatemapwidth" href="#usmapstatemapwidth">**`stateMapWidth`**</a>: The width of the state map in # of pixels. Optional, defaults to 2,000. 

* <a name="usmapstatemapheight" href="#usmapstatemapheight">**`stateMapHeight`**</a>: The height of the state map in # of pixels. Optional, defaults to 1,000. 

* <a name="usmapzoomfactor" href="#usmapzoomfactor">**`zoomFactor`**</a>: The zoom factor between the state map and the county map. This field is optional and defaults to 6. When [county](#usmapcounty) does not exist, this field should not exist either. 

* <a name="usmapzoomtype" href="#usmapzoomtype">**`zoomType`**</a>: type of the zoom between the state map and the county map. Can be either `literal`, `jump` or `none`. `none` implies that the two levels are disconnected and that it is the developer's job to connect them up. This field is optional and defaults to `literal`. When [county](#usmapcounty) does not exist, this field should not exist either. 

* <a name="usmaplegendtitle" href="#usmaplegendtitle">**`legendTitle`**</a>: Title of the color legends, a string with 80 characters maximum. This field is optional and defaults to an empty string.

* <a name="usmaptooltipalias" href="#usmaptooltipalias">**`tooltipAlias`**</a>: An alias (e.g. "Crime rate") for "Rate" in the tooltip popovers (shown when the user hovers over states or counties), 20 characters maximum. This field is optional and defaults to "Rate". 


# Static Aggregations
Static aggregations are a suite of templates which features 1) the underlying data is a SQL group by aggregation query and 2) the graphics are static (i.e. pan is not supported). Currently Kyrix offers five types of static aggregations: pie charts, bar charts, treemaps, circle packs and word clouds. See GIFs below. 
<div align="center">
<img src="https://media.giphy.com/media/ZLum4UFf6Q2qCqd95X/giphy.gif" width = "400" height = "370"/>
<img src="https://media.giphy.com/media/LDc0vbralgYw1O40dj/giphy.gif" width = "400" height = "370"/>
<img src="https://media.giphy.com/media/WNNdrNzxWzWRe0p0pg/giphy.gif" width = "400" height = "370"/>
<img src="https://media.giphy.com/media/2rXBRiqvUdyVdnddsa/giphy.gif" width = "400" height = "370"/>
<img src="https://media.giphy.com/media/wOfQlocnm7rOmvwUJv/giphy.gif" width = "400" height = "370"/>
</div>



By passing a JSON specification of a static aggregation into [`Project.addStaticAggregation`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddstaticaggregation), you can add a static aggregation into an encompassing Kyrix application, either as a canvas, or a set of new layers of an existing canvas. 

### Layers and Data Bindings
[`Project.addStaticAggregation`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddstaticaggregation) creates two new layers on an existing canvas, or a new canvas. These two layers are respectively:
* **Layer 0**. The aggregation layer, which consists of aggregation objects (e.g. treemap rectangle, bar, pie). Each object is bound with columns in [query.dimensions](#staticaggregationquerydimensions), and a field called `kyrixAggValue` which is the numeric aggregation. 
* **Layer 1**. An invisible non-aggregation layer, which holds a sample subset of data items being aggregated. The columns present in these data items are from [query.dimensions](#staticaggregationquerydimensions), [query.stackDimensions](#staticaggregationquerystackdimensions), [query.measure](#staticaggregationquerymeasure) and [query.sampleFields](#staticaggregationquerysamplefields). This layer is normally used to show in a web application the underlying data being aggregated, using the [web embedding APIs](https://github.com/tracyhenry/Kyrix/wiki/Web-Embedding). 

### JSON Schema
We document how to specify a static aggregation in JSON down below. The JSON schema is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/template-api/json-schema/StaticAggregation.json). An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/Pie.js). 

* <a name="staticaggregationdb" href="#staticaggregationdb">**`db`**</a>: defines the database in which data is stored, **required**.

* <a name="staticaggregationquery" href="#staticaggregationquery">**`query`**</a>: an object which defines how to fetch data from [db](#staticaggregationdb), **required**. Basically, this object has information needed to form a SQL group-by query.
  * <a name="staticaggregationquerytable" href="#staticaggregationquerytable">**`table`**</a>: the name of the database table which stores the data for the static aggregation, **required**. 
  * <a name="staticaggregationquerydimensions" href="#staticaggregationquerydimensions">**`dimensions`**</a>: an array of columns in [query.table](#staticaggregationquerytable) which will be present in the `GROUP BY` clause of the SQL query, **required**. Each unique value combination of the dimension columns will correspond to one object in the static aggregation (e.g. a treemap rectangle). 
  * <a name="staticaggregationquerymeasure" href="#staticaggregationquerymeasure">**`measure`**</a>: a string representing the aggregation metric being calculated, **required**. This string should be in the form `Func(col)` where `Func` is one of the following: `AVG`, `SUM`, `COUNT`, `MAX` or `MIN`, and `col` is a column in [query.table](#staticaggregationquerytable) or `*`. The SQL group by query for the static aggregation can be formed with this field and [query.dimensions](#staticaggregationquerydimensions) (plus [query.stackDimensions](#staticaggregationquerystackdimensions) for stacked bar charts). 
  * <a name="staticaggregationquerystackdimensions" href="#staticaggregationquerystackdimensions">**`stackDimensions`**</a>: an array of columns in [query.table](#staticaggregationquerytable) which specifies the dimension columns from which a stacked bar chart is stacked. Only allowed when [type](#staticaggregationtype) is `bar`. This field is optional and defaults to an empty array. 
  * <a name="staticaggregationquerysamplefields" href="#staticaggregationquerysamplefields">**`sampleFields`**</a>: an array of column names in [query.table](#staticaggregationquerytable) which, together with all columns in [query.dimensions](#staticaggregationquerydimensions), [query.stackDimensions](#staticaggregationquerystackdimensions) and [query.measure](#staticaggregationquerymeasure), form the data for the invisible non-aggregation layer. The columns in [query.dimensions](#staticaggregationquerydimensions), [query.measure](#staticaggregationquerymeasure) and [query.sampleFields](#staticaggregationquerysamplefields) need to be disjoint. This field is optional and defaults to an empty array.

  Note that Kyrix only fetches a limited number of groups to the frontend for rendering. This is to avoid slow DB results and visual clutter. 

* <a name="staticaggregationtype" href="#staticaggregationtype">**`type`**</a>: type of the static aggregation. Can be one of the following values: `pie`, `bar`, `treemap`, `circlePack` or `wordCloud`. 

* <a name="staticaggregationtooltip" href="#staticaggregationtooltip">**`tooltip`**</a>: an object which defines what to show as tooltip when the user hovers over an object (e.g. a treemap rectangle). This field is optional. By default the tooltips show all columns in [query.dimensions](#staticaggregationquerydimensions) (plus [query.stackDimensions](#staticaggregationstackdimensions) for stacked bar charts) and the aggregation metric calculated by [query.measure](#staticaggregationquerymeasure).
  * <a name="staticaggregationtooltipcolumns" href="#staticaggregationtooltipcolumns">**`columns`**</a>: an array of columns that show up in tooltips, **required** when [tooltip](#staticaggregationtooltip) is present. The aggregation column (generated by [query.measure](#staticaggregationquerymeasure)) can be specified as `kyrixAggValue`.
  * <a name="staticaggregationtooltipaliases" href="#staticaggregationtooltipaliases">**`aliases`**</a>: an array of aliases for [tooltip.columns](#staticaggregationtooltipcolumns), **required** when [tooltip](#staticaggregationtooltip) is present. Should have the same number of elements as [tooltip.columns](#staticaggregationtooltipcolumns). 

* <a name="staticaggregationcolorscheme" href="#staticaggregationcolorscheme">**`colorScheme`**</a>: D3 color scheme used for the static aggregation.  When [type](#staticaggregationtype) is `pie`, `bar` or `wordCloud`, the color scheme should be one of the categorical schemes allowed [here](https://github.com/tracyhenry/Kyrix/blob/5b4549555a085fa7dc282dc341eac2703bf8fd8f/compiler/src/template-api/json-schema/StaticAggregation.json#L6-L15). When [type](#staticaggregationtype) is `treemap` or `circlePack`, the color scheme should be one of the interpolated schemes allowed [here](https://github.com/tracyhenry/Kyrix/blob/b7d1451b3bc79f7d037124e3bdea44f3e3bab1aa/compiler/src/template-api/json-schema/StaticTreemap.json#L74-L100). This field is optional. When [type](#staticaggregationtype) is `pie`, `bar` or `wordCloud`, this field defaults to `schemeTableau10`. When [type](#staticaggregationtype) is `treemap` or `circlePack`, this field defaults to `interpolateGnBu`. 
Note that when [type](#staticaggregationtype) is `pie`, the color count in the scheme imposes a limit on the number of pies. If the [query](#staticaggregationquery) produces more categories than the number of colors available in the color scheme, only the categories with the largest aggregation metrics will be shown. 
When [type](#staticaggregationtype) is `bar`, this scheme does not take effect if [query.stackDimensions](#staticaggregationquerystackdimensions) is empty or not present (i.e. when the bar chart is not stacked). In non-stacked barcharts, the color of the bars defaults to `#80b1d3`. 

* <a name="staticaggregationtransition" href="#staticaggregationtransition">**`transition`**</a>: a boolean indicating whether transitions are desired. This field is optional and defaults to `true`. 

* <a name="staticaggregationlegend" href="#staticaggregationlegend">**`legend`**</a>: an object which defines the legend for the static aggregation. 
  * <a name="staticaggregationlegendtitle" href="#staticaggregationlegendtitle">**`title`**</a>: a string which represents the title of the legend. 80 characters maximum. This field is optional and defaults to an empty string. 
  * <a name="staticaggregationlegenddomain" href="#staticaggregationlegenddomain">**`domain`**</a>: a JS object which maps raw category values to desired aliases. Only allowed for pies and stacked bar charts. This field is optional and defaults to an empty JS map. Note that if there are multiple columns present in one category, the raw category values should be specified as values from those columns joined using the underscore. Also note that  for pie charts, categories are determined by [query.dimensions](#staticaggregationquerydimensions) where as for stacked bar charts, categories are determined by [query.stackDimensions](#staticaggregationstackdimensions). 

* <a name="staticaggregationwidth" href="#staticaggregationwidth">**`width`**</a>: a number between 600 and 1,500 which represents the width of the static aggregation. This field is optional and defaults to 1,000.

* <a name="staticaggregationheight" href="#staticaggregationheight">**`height`**</a>: a number between 600 and 1,500 which represents the height of the static aggregation. This field is optional and defaults to 1,000.

* <a name="staticaggregationtextfields" href="#staticaggregationtextfields">**`textFields`**</a>: An array of columns representing the fields in the data to show in objects (e.g. treemap rectangles, texts for word clouds). Only allowed when [type](#staticaggregationtype) is `treemap`, `circlePack` or `wordCloud`. This field is optional and defaults to an empty array, which indicates that no text will be shown. The columns specified must be [dimension](#staticaggregationdimensions) fields. 

* <a name="staticaggregationpadding" href="#staticaggregationpadding">**`padding`**</a>: a number between 0 and 15 (pixels) representing the amount of padding between objects (e.g. treemap rectangles). Only allowed when [type](#staticaggregationtype) is `treemap`, `circlePack` or `wordCloud`. This field is optional and defaults to 3. 

* <a name="staticaggregationradius" href="#staticaggregationradius">**`radius`**</a>: a number between 100 and 400 representing the outer radius of the pie chart. Only allowed when [type](#staticaggregationtype) is `pie`. This field is optional and defaults to 300. 

* <a name="staticaggregationaxis" href="#staticaggregationaxis">**`axis`**</a>: an object defining the axes. Only allowed when [type](#staticaggregationtype) is `bar`. 
	* <a name="staticaggregationaxisxtitle" href="#staticaggregationaxisxtitle">**`xTitle`**</a>: a string to show as the title of the x axis. 
	* <a name="staticaggregationaxisytitle" href="#staticaggregationaxisytitle">**`yTitle`**</a>: a string to show as the title of the y axis. 

* <a name="staticaggregationcloud" href="#staticaggregationcloud">**`cloud`**</a>: an object for customizing word clouds. Only allowed when [type](#staticaggregationtype) is `wordCloud`. 
	* <a name="staticaggregationcloudfontfamily" href="#staticaggregationcloudfontfamily">**`fontFamily`**</a>: the font family of the words. Defaults to `Impact`. 
	* <a name="staticaggregationcloudrotation" href="#staticaggregationcloudrotation">**`rotation`**</a>: an array of angles (in degrees) from which the orientation of the words will be randomly drawn. Defaults to an array with only 0, i.e., all words are horizontal. 
	* <a name="staticaggregationcloudmaxtextlength" href="#staticaggregationcloudmaxtextlength">**`maxTextLength`**</a>: maximum length of the words. Defaults to 15 characters. If a word is larger than this length, only a prefix with `maxTextLength characters plus an ellipsis are shown. 
	* <a name="staticaggregationcloudmintextsize" href="#staticaggregationcloudmintextsize">**`minTextSize`**</a>: minimum font size of the words. Defaults to 15 pixels. 
	* <a name="staticaggregationcloudmaxtextsize" href="#staticaggregationcloudmaxtextsize">**`maxTextSize`**</a>: maximum font size of the words. Defaults to 60 pixels. 



