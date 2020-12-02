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

# Pie Charts

By passing a JSON specification of a pie chart into [`Project.addPie`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddpie), you can add a pie chart into an encompassing Kyrix application, either as a canvas, or a set of new layers of an existing canvas. 

<p align="center">
<img src="https://media.giphy.com/media/ZLum4UFf6Q2qCqd95X/giphy.gif" width = "500"/>
</p>

### Layers and Data Bindings
[`Project.addPie`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddpie) creates two new layers on an existing canvas, or a new canvas. These two layers are respectively:
* **Layer 0**. The aggregation layer, which consists of pies. Each pie is bound with columns in [query.dimensions](#piequerydimensions), and a field called `kyrixAggValue` which is the numeric aggregation of the pie. 
* **Layer 1**. An invisible non-aggregation layer, which holds a sample subset of data items being aggregated. The columns present in these data items are from [query.dimensions](#piequerydimensions), [query.measure](#piequerymeasure) and [query.sampleFields](#piequerysamplefields). This layer is normally used to show the underlying data being aggregated in a web application, using the [web embedding APIs](https://github.com/tracyhenry/Kyrix/wiki/Web-Embedding). 

### JSON Schema
We document how to specify a pie chart in JSON down below. The JSON schema is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/template-api/json-schema/Pie.json). An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/Pie.js). 

* <a name="piedb" href="#piedb">**`db`**</a>: defines the database in which data is stored, **required**.

* <a name="piequery" href="#piequery">**`query`**</a>: an object which defines how to fetch data from [db](#piedb), **required**. Basically, this object has information needed to form a SQL group-by query.
  * <a name="piequerytable" href="#piequerytable">**`table`**</a>: the name of the database table which stores the data for the pie chart, **required**. 
  * <a name="piequerydimensions" href="#piequerydimensions">**`dimensions`**</a>: an array of columns in [query.table](#piequerytable) which will be present in the `GROUP BY` clause of the SQL query, **required**. Each unique value combination of the dimension columns will correspond to one pie in the pie chart. 
  * <a name="piequerymeasure" href="#piequerymeasure">**`measure`**</a>: a string representing the aggregation metric being calculated, **required**. This string should be in the form `Func(col)` where `Func` is one of the following: `AVG`, `SUM`, `COUNT`, `MAX` or `MIN`, and `col` is a column in [query.table](#piequerytable) or `*`. The SQL group by query for the pie chart can be formed using this field and [query.dimensions](#piequerydimensions). 
  * <a name="piequerysamplefields" href="#piequerysamplefields">**`sampleFields`**</a>: an array of column names in [query.table](#piequerytable) which, together with all columns in [query.dimensions](#piequerydimensions) and [query.measure](#piequerymeasure), form the data for the invisible non-aggregation layer. The columns in [query.dimensions](#piequerydimensions), [query.measure](#piequerymeasure) and [query.sampleFields](#piequerysamplefields) need to be disjoint. This field is optional and defaults to an empty array.

* <a name="pietooltip" href="#pietooltip">**`tooltip`**</a>: an object which defines what to show as tooltip when the user hovers over a pie. This field is optional. By default the tooltips show all columns in [query.dimensions](#piequerydimensions) and the aggregation metric calculated by [query.measure](#piequerymeasure).
  * <a name="pietooltipcolumns" href="#pietooltipcolumns">**`columns`**</a>: an array of columns that show up in tooltips, **required** when [tooltip](#pietooltip) is present. The aggregation column (generated by [query.measure](#piequerymeasure)) can be specified as `value`.
  * <a name="pietooltipaliases" href="#pietooltipaliases">**`aliases`**</a>: an array of aliases for [tooltip.columns](#pietooltipcolumns), **required** when [tooltip](#pietooltip) is present. Should have the same number of elements as [tooltip.columns](#pietooltipcolumns). 

* <a name="pieradius" href="#pieradius">**`radius`**</a>: a number between 100 and 400 representing the outer radius of the pie chart. This field is optional and defaults to 300. 

* <a name="piecolorscheme" href="#piecolorscheme">**`colorScheme`**</a>: D3 color scheme used for the pie chart, which should be one of the values allowed [here](https://github.com/tracyhenry/Kyrix/blob/48472365360372f3892d31baf390953cfe611f81/compiler/src/template-api/json-schema/Pie.json#L70-L79). This field is optional, and defaults to `schemeTableau10`. Note that the color count in the scheme imposes a limit on the number of pies. If the SQL group by query produces more categories than the number of colors available in the color scheme, only the 
categories with the maximum aggregation metrics will be shown. 

* <a name="pietransition" href="#pietransition">**`transition`**</a>: a boolean indicating whether transitions are desired. This field is optional and defaults to `true`. 

* <a name="pielegend" href="#pielegend">**`legend`**</a>: an object which defines the legend for the pie chart. 
  * <a name="pielegendtitle" href="#pielegendtitle">**`title`**</a>: a string which represents the title of the legend. 80 characters maximum. This field is optional and defaults to an empty string. 
  * <a name="pielegenddomain" href="#pielegenddomain">**`domain`**</a>: a JS object which maps raw category values to desired aliases. This field is optional and defaults to an empty JS map. Note that if there are multiple columns present in [query.dimensions](#piequerydimensions), the raw category values should be values from those columns joined using the underscore.

* <a name="piewidth" href="#piewidth">**`width`**</a>: a number between 600 and 1,500 which represents the width of the pie chart. This field is optional and defaults to 1,000.

* <a name="pieheight" href="#pieheight">**`height`**</a>: a number between 600 and 1,500 which represents the height of the pie chart. This field is optional and defaults to 1,000.

# Static Hierarchies

By passing a JSON specification of a static hierarchy into [`Project.addStaticHierarchy`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddstatichierarchy), you can add a static hierarchy (a treemap, or a circle pack) into an encompassing Kyrix application, either as a canvas, or a set of new layers of an existing canvas. 

<div align="center">
<img src="https://media.giphy.com/media/LDc0vbralgYw1O40dj/giphy.gif" width = "400"/>
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://media.giphy.com/media/WNNdrNzxWzWRe0p0pg/giphy.gif" width = "400"/>
</div>

### Layers and Data Bindings
[`Project.addStaticHierarchy`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddstaticHierarchy) creates two new layers on an existing canvas, or a new canvas. These two layers are respectively:
* **Layer 0**. The aggregation layer, which consists of treemap rectangles/pack circles. Each rectangle is bound with columns in [query.dimensions](#statichierarchyquerydimensions), and a field called `kyrixAggValue` which is the numeric aggregation. 
* **Layer 1**. An invisible non-aggregation layer, which holds a sample subset of data items being aggregated. The columns present in these data items are from [query.dimensions](#statichierarchyquerydimensions), [query.measure](#statichierarchyquerymeasure) and [query.sampleFields](#statichierarchyquerysamplefields). This layer is normally used to show the underlying data being aggregated in a web application, using the [web embedding APIs](https://github.com/tracyhenry/Kyrix/wiki/Web-Embedding). 

### JSON Schema
We document how to specify a static hierarchy in JSON down below. The JSON schema is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/template-api/json-schema/StaticHierarchy.json). An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/StaticTreemap.js). 

* <a name="statichierarchydb" href="#statichierarchydb">**`db`**</a>: defines the database in which data is stored, **required**.

* <a name="statichierarchyquery" href="#statichierarchyquery">**`query`**</a>: an object which defines how to fetch data from [db](#statichierarchydb), **required**. Basically, this object has information needed to form a SQL group-by query.
  * <a name="statichierarchyquerytable" href="#statichierarchyquerytable">**`table`**</a>: the name of the database table which stores the data for the static hierarchy, **required**. 
  * <a name="statichierarchyquerydimensions" href="#statichierarchyquerydimensions">**`dimensions`**</a>: an array of columns in [query.table](#statichierarchyquerytable) which will be present in the `GROUP BY` clause of the SQL query, **required**. Each unique value combination of the dimension columns will correspond to one object in the static hierarchy (a treemap rectangle or a pack circle). 
  * <a name="statichierarchyquerymeasure" href="#statichierarchyquerymeasure">**`measure`**</a>: a string representing the aggregation metric being calculated, **required**. This string should be in the form `Func(col)` where `Func` is one of the following: `AVG`, `SUM`, `COUNT`, `MAX` or `MIN`, and `col` is a column in [query.table](#statichierarchyquerytable) or `*`. The SQL group by query for the static hierarchy can be formed using this field and [query.dimensions](#statichierarchyquerydimensions). 
  * <a name="statichierarchyquerysamplefields" href="#statichierarchyquerysamplefields">**`sampleFields`**</a>: an array of column names in [query.table](#statichierarchyquerytable) which, together with all columns in [query.dimensions](#statichierarchyquerydimensions) and [query.measure](#statichierarchyquerymeasure), form the data for the invisible non-aggregation layer. The columns in [query.dimensions](#statichierarchyquerydimensions), [query.measure](#statichierarchyquerymeasure) and [query.sampleFields](#statichierarchyquerysamplefields) need to be disjoint. This field is optional and defaults to an empty array.

* <a name="statichierarchytooltip" href="#statichierarchytooltip">**`tooltip`**</a>: an object which defines what to show as tooltip when the user hovers over an object (a treemap rectangle or a pack circle). This field is optional. By default the tooltips show all columns in [query.dimensions](#statichierarchyquerydimensions) and the aggregation metric calculated by [query.measure](#statichierarchyquerymeasure).
  * <a name="statichierarchytooltipcolumns" href="#statichierarchytooltipcolumns">**`columns`**</a>: an array of columns that show up in tooltips, **required** when [tooltip](#statichierarchytooltip) is present. The aggregation column (generated by [query.measure](#statichierarchyquerymeasure)) can be specified as `value`.
  * <a name="statichierarchytooltipaliases" href="#statichierarchytooltipaliases">**`aliases`**</a>: an array of aliases for [tooltip.columns](#statichierarchytooltipcolumns), **required** when [tooltip](#statichierarchytooltip) is present. Should have the same number of elements as [tooltip.columns](#statichierarchytooltipcolumns). 

* <a name="statichierarchypadding" href="#statichierarchypadding">**`padding`**</a>: a number between 0 and 15 (pixels) representing the amount of padding between objects (treemap rectangles/pack circles). This field is optional and defaults to 3. 

* <a name="statichierarchytextfields" href="#statichierarchytextfields">**`textFields`**</a>: An array of columns representing the fields in the data to show in objects (treemap rectangles/pack circles). This field is optional and defaults to an empty array, which indicates that no text will be shown in the rectangles. This columns specified must be [dimension](#statichierarchydimensions) fields. 

* <a name="statichierarchycolorscheme" href="#statichierarchycolorscheme">**`colorScheme`**</a>: D3 color scheme used for the static hierarchy, which should be one of the values allowed [here](https://github.com/tracyhenry/Kyrix/blob/b7d1451b3bc79f7d037124e3bdea44f3e3bab1aa/compiler/src/template-api/json-schema/StaticTreemap.json#L74-L100). This field is optional, and defaults to `interpolateGnBu`. 

* <a name="statichierarchytransition" href="#statichierarchytransition">**`transition`**</a>: a boolean indicating whether transitions are desired. This field is optional and defaults to `true`. 

* <a name="statichierarchylegend" href="#statichierarchylegend">**`legend`**</a>: an object which defines the legend for the static hierarchy. 
  * <a name="statichierarchylegendtitle" href="#statichierarchylegendtitle">**`title`**</a>: a string which represents the title of the legend. 80 characters maximum. This field is optional and defaults to an empty string. 

* <a name="statichierarchywidth" href="#statichierarchywidth">**`width`**</a>: a number between 600 and 1,500 which represents the width of the static hierarchy. This field is optional and defaults to 1,000.

* <a name="statichierarchyheight" href="#statichierarchyheight">**`height`**</a>: a number between 600 and 1,500 which represents the height of the static hierarchy. This field is optional and defaults to 1,000.

# Bar Charts
<p align="center">
<img src="https://media.giphy.com/media/2rXBRiqvUdyVdnddsa/giphy.gif" width = "500"/>
</p>


