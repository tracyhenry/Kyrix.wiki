



Kyrix-S is an extension to the core Kyrix system, providing a simple declarative grammar for authoring large-scale zooming-based scatterplots, which we call _**Scalable Scatterplot Visualizations**_ (or _**SSV**_). Kyrix-S's declarative grammar is a high-level concise grammar built on top of the lower-level Kyrix grammar, which enables authoring of a complex SSV in tens of lines of JSON.

# An Example
<p align="center">
<a href="https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/nba_cmv">
<img src="https://media.giphy.com/media/d7xqGWf1Q4sftNOuZd/giphy.gif" width = "500"/>
</a>
</p>

The above GIF shows an SSV of NBA basketball games in the season of 2017~2018. The horizontal/vertical axis is the score of the home/away team. Each circle represents a cluster of games, with the number inside it being the cluster size. As one zooms in, the circles get collapsed into a bunch of smaller circles. When you hover over a circle, you see three games between the highest-ranked teams in that cluster, as well as a polygon indicating the boundary of the cluster.

To author this SSV using Kyrix-S, you only need to write the following JSON specification:
```javascript
{
    data: {  
        db: "nba",  
        query: “SELECT * FROM games"  
    },  
    layout: {  
        x: {  
            field: "home_score",  
            extent: [69, 149]  
        },  
        y: {  
            field: "away_score",  
            extent: [69, 148]  
        },  
        z: {  
            field: "agg_rank",  
            order: "asc"  
        }  
    },  
    marks: {  
        cluster: {  
            mode: "circle"
        },  
        hover: {  
            rankList: {  
                mode: "tabular",  
                fields: ["home_team", "away_team", "home_score", "away_score"],  
                topk: 3  
            },  
            boundary: "convexhull"  
         }  
    },  
    config: {  
        axis: true  
    }  
};
```

Run the following commands in the root folder to bring up this application after the docker containers are started:
```
> cd compiler/examples/template-api-examples
> cp ../../../docker-scripts/compile.sh compile.sh
> chmod +x compile.sh
> sudo ./compile.sh SSV_circle.js
```
More examples can be found [here](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/template-api-examples). 

# Authoring an SSV with Kyrix-S
As an extension, Kyrix-S interoperates with Kyrix through the [Project.addSSV](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddssv) call. By passing a JSON specification of an SSV into `Project.addSSV`, you can add one SSV into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. 

### Layers and Data Bindings
[Project.addSSV](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddssv) creates two new layers on an existing canvas, or a new canvas. These two layers are respectively:
* **Layer 0**. The scatterplot layer, which consists of objects. Each object is bound with columns specified in [query](#dataquery).
* **Layer 1**. A static legend layer with no data bindings. 


### A Declarative Grammar for SSVs
We document how to specify an SSV in JSON down below. The complete JSON schema is [here](https://github.com/tracyhenry/Kyrix/blob/18c2ee74a5d66a9f79e5f4324c21eb3d02ad1c02/compiler/src/template-api/json-schema/SSV.json#L1).

* <a name="data" href="#data">**`data`**</a>: defines the data being visualized, **required**. 
  *  <a name="dataquery" href="#dataquery">**`query`**</a>: a SQL query to fetch data for the SSV, **required**. Each record in the query result should correspond to one **base object** in the scatterplot, regardless of whether the SSV shows aggregated information. For example, if the SSV shows aggregated circles of NBA games, the query should select NBA games. Do not worry about the aggregation, which is handled by Kyrix-S. The query should not contain `LIMIT`. 

  *  <a name="datadb" href="#datadb">**`db`**</a>: the database in which [data.query](#dataquery) should be run, **required**.
  *  <a name="datacolumnnames" href="#datacolumnnames">**`columnNames`**</a>: an optional array specifying the field names for the query results. This is used in specifying [layout](#layout)-related information, [aggregation](#marksclusteraggregate) or [tooltips](#markshovertooltip). This field is optional. If not specified, Kyrix-S will use the column names returned by the database. 
* <a name="layout" href="#layout">**`layout`**</a>: controls the placement of the marks in the multi-scale zooming space, **required**. 
  * <a name="layoutx" href="#layoutx">**`x`**</a>: defines the horizontal axis of the SSV, **required**.
     * <a name="layoutxfield" href="#layoutxfield">**`field`**</a>: a quantitative field in the query result that maps to the horizontal axis of the SSV, **required**. This should be one of [data.columnNames](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* <a name="layoutxextent" href="#layoutxextent">**`extent`**</a>: an optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of [layout.x.field](#layoutxfield) will be used as the visible range. This field is **required** when [config.axis](#configaxis) is true. This field should not be present when [layout.geo](#layoutgeo) is present. 
  * <a name="layouty" href="#layouty">**`y`**</a>: defines the vertical axis of the SSV.
	* <a name="layoutyfield" href="#layoutyfield">**`field`**</a>: a quantitative field in the query result that maps to the vertical axis of the SSV. This should be one of [data.columnNames](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* <a name="layoutyextent" href="#layoutyextent">**`extent`**</a>: an optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of [layout.x.field](#layoutxfield) will be used as the visible range. This field is **required** when [config.axis](#configaxis) is true. This field should not be present when [layout.geo](#layoutgeo) is present. 
  * <a name="layoutz" href="#layoutz">**`z`**</a>: defines how objects are distributed across zoom levels, **required**. 
    * <a name="layoutzfield" href="#layoutzfield">**`field`**</a>: a quantitative field in the query result which indicates that distribution of objects across zoom levels is based on ranking of this field, **required**. 
    * <a name="layoutzorder" href="#layoutzorder">**`order`**</a>: can be either `asc` or `desc`, indicating that the smaller/larger `field` is, the more likely that an object will appear on top zoom levels, **required**. 
  * <a name="layoutoverlap" href="#layoutoverlap">**`overlap`**</a>: a number between 0 and 1 indicating how much overlap between objects is desired, with 0 meaning arbitrary overlap is allowed and 1 meaning **no** overlap is allowed. Note that this only sets the _upper bound_ on the amount of overlap. Kyrix-S will space the objects more if visual density becomes too high in some regions. This field is optional, defaults to 0 when [mark.cluster.mode](#markclustermode) is `heatmap`, and defaults to 1 otherwise. 
  * <a name="layoutgeo" href="#layoutgeo">**`geo`**</a>: defines the initial viewport location for geographic dimensions. If this field is present, Kyrix-S assumes that [x](#layoutx) is longitude and [y](#layouty) is latitude, and adds to the database table specified in [data.query](#dataquery) two columns `kyrix_geo_x` and `kyrix_geo_y` representing the screen coordinates on the top zoom level. Therefore, if you'd like Kyrix-S to help you transform lat/lon into screen coordinates, make sure the query has only one table in the `FROM` clause. Lastly, to make sure Kyrix-S successfully transforms the coordinates, you need to make sure either [data.db](#datadb) equals `kyrix`, or run the following command to install d3 in your database: `sudo docker exec -it kyrix_db_1 su - postgres -c "./install-d3.sh [dbname]"`
    * <a name="layoutgeocenter" href="#layoutgeocenter">**`center`**</a>: a two-number array specifying the center of the initial geo viewport, **required** when [layout.geo](#layoutgeo) is present. The first number is latitude. The second number is longitude. 
    * <a name="layoutgeolevel" href="#layoutgeolevel">**`level`**</a>: an integer between 0 and 19 specifying the zoom level of the initial geo viewport, **required** when [layout.geo](#layoutgeo) is present. On zoom level 0, the entire world is projected onto a 256*256 tile. To specify a US-centric viewport, use `layout.geo.center=[39.5, -98.5]` and `layout.geo.level=5`. 

   Note that null values in [layout.x.field](#layoutxfield), [layout.y.field](#layoutyfield) and [layout.z.field](#layoutzfield) will be regarded as 0. So make sure the missing values in the data are properly imputed. 

* <a name="marks" href="#marks">**`marks`**</a>: defines the visual representation of one or more objects, and is consisted of two components, `cluster` and `hover`, **required**. 
  * <a name="markscluster" href="#markscluster">**`cluster`**</a>: cluster marks are static marks rendering one or a cluster of objects, **required**. 
    * <a name="marksclustermode" href="#marksclustermode">**`mode`**</a>: defines the type of visual marks, **required**. There're six types in total: [circle](#an-example), [heatmap](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_heatmap.js), [radar](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_radar.js), [pie](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_pie.js), [dot](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_dot.js) and [custom](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_custom.js). The last mode `custom` requires a custom renderer (see [marks.cluster.custom](#marksclustercustom)), and the maximum width/height of an object (see [marks.cluster.config.bboxW](#marksclusterconfigbboxw)). 
    * <a name="marksclusteraggregate" href="#marksclusteraggregate">**`aggregate`**</a>: defines the aggregation information needed to render a cluster of objects, and is consisted of an array of `measures` and `dimensions`, which together forming a SQL aggregation query. 
      * <a name="marksclusteraggregatemeasures" href="#marksclusteraggregatemeasures">**`measures`**</a>: defines what aggregation statistics to be calculated and on what fields, and is optional. If not specified, by default Kyrix-S computes `count(*)` for each cluster of objects. If specified, it should be an array with each element being an object with the following fields:
	      * <a name="marksclusteraggregatemeasuresfield" href="#marksclusteraggregatemeasuresfield">**`field`**</a>: name of the field on which this aggregation statistic is calculated, which should be either `*` when specifying `count`, or a quantitative field from the query results, **required**. 
	      * <a name="marksclusteraggregatemeasuresfunction" href="#marksclusteraggregatemeasuresfunction">**`function`**</a>: the aggregation statistic to be calculated, and can be one of `count`, `sum`, `avg`, `min`, `max`and `sqrsum`, **required**. 
	      * <a name="marksclusteraggregatemeasuresextent" href="#marksclusteraggregatemeasuresextent">**`extent`**</a>: an optional two-number array specifying the range of the calculated aggregation statistic, **required** for `radar`. 

         In the case where you want to specify the same function for many fields, you can instead specify this component as an object, with `fields` being an array of field names (**required**), `function` being the aggregation statistic (**required**), and `extent` being the range for all measures. See [here](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/compiler/examples/template-api-examples/SSV_radar.js#L43-L56) for an example.
         For modes `circle` and `heatmap` at most one measure can be specified. For mode `pie` there needs to be exactly one measure specified. For mode `dot` no measure is allowed. 
      * <a name="marksclusteraggregatedimensions" href="#marksclusteraggregatedimensions">**`dimensions`**</a>: defines how objects are grouped when calculating aggregation statistics, and is optional. If not specified, no grouping is performed. If specified, it should be an array with each element being an object with the following fields:
        * <a name="marksclusteraggregatedimensionsfield" href="#marksclusteraggregatedimensionsfield">**`field`**</a>: name of the field of a grouping column, which should be a categorical field from the query results, **required**. 
        * <a name="marksclusteraggregatedimensionsdomain" href="#marksclusteraggregatedimensionsdomain">**`domain`**</a>: an array of strings indicating all possible values of `field`, **required**.

         For modes `circle`, `heatmap`, `radar` and `dot`, grouping is not supported. So you do not need to specify `dimensions` for those modes. 

    * <a name="marksclustercustom" href="#marksclustercustom">**`custom`**</a>: a rendering function `f(svg, data, args)` for the [custom mode](#marksclustermode) which converts a set of data items `data` to visual marks and attaches them to `svg`, **required** when [marks.cluster.mode](#marksclustermode) is `custom`. Each data item in `data` is the representative object of a cluster of objects, with an additional  field `clusterAgg` containing aggregation statistics of this cluster. To access the size of the cluster, you can write `d.clusterAgg["count(*)"]` where `d` is the data item. If there is grouping, you can write `d.clusterAgg["medical_male_avg(salary)"]`, which is the average salary of male employees in the medical department in this cluster. `args` is a dictionary containing lots of useful information about the encompassing Kyrix application, similar to the input of a [Kyrix layer renderer](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#laddrendering). [An example](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/template-api-examples/SSV_custom.js). 
    * <a name="marksclusterconfig" href="#marksclusterconfig">**`config`**</a>: a set of optional parameters for customizing the looks of the cluster marks. 
      * <a name="marksclusterconfigbboxw" href="#marksclusterconfigbboxw">**`bboxW`**</a>: the width of the bounding box of all cluster marks. You need to specify this if and only if you are using the `custom` mode.
      * <a name="marksclusterconfigbboxh" href="#marksclusterconfigbboxh">**`bboxH`**</a>: the height of the bounding box of all cluster marks. You need to specify this if and only if you are using the `custom` mode.
      * <a name="marksclusterconfigcircleminsize" href="#marksclusterconfigcircleminsize">**`circleMinSize`**</a>: the minimum size of the circles in the `circle` mode. Defaults to 30. 
      * <a name="marksclusterconfigcirclemaxsize" href="#marksclusterconfigcirclemaxsize">**`circleMaxSize`**</a>: the maximum size of the circles in the `circle` mode. Defaults to 70.
      * <a name="marksclusterconfigheatmapradius" href="#marksclusterconfigheatmapradius">**`heatmapRadius`**</a>: the radius of an object in the `heatmap` mode. Defaults to 80.
      * <a name="marksclusterconfigheatmapopacity" href="#marksclusterconfigheatmapopacity">**`heatmapOpacity`**</a>: the opacity of heatmaps in the `heatmap` mode, between 0 and 1. Defaults to 1. 
      * <a name="marksclusterconfigradarradius" href="#marksclusterconfigradarradius">**`radarRadius`**</a>: the radius of a radar in the `radar` mode. Defaults to 80. 
      * <a name="marksclusterconfigradarticks" href="#marksclusterconfigradarticks">**`radarTicks`**</a>: the number of ticks on an axis of a radar in the `radar` mode. Defaults to 5. 
      * <a name="marksclusterconfigpieinnerradius" href="#marksclusterconfigpieinnerradius">**`pieInnerRadius`**</a>: the inner radius of a pie in the `pie` mode. Defaults to 1 (pixel). 
      * <a name="marksclusterconfigpieouterradius" href="#marksclusterconfigpieouterradius">**`pieOuterRadius`**</a>: the outer radius of a pie in the `pie` mode. Defaults to 80. 
      * <a name="marksclusterconfigpiecornerradius" href="#marksclusterconfigpiecornerradius">**`pieCornerRadius`**</a>: the corner radius of a pie in the `pie` mode. Defaults to 5. 
      * <a name="marksclusterconfigpielegendtitle" href="#marksclusterconfigpielegendtitle">**`pieLegendTitle`**</a>: title of the legend for pie-chart based SSVs. Defaults to `"legend"`.
      * <a name="marksclusterconfigpielegenddomain" href="#marksclusterconfigpielegenddomain">**`pieLegendDomain`**</a>: domain of the legends for pie-chart based SSVs. Should be specified as an array of strings. If not specified, Kyrix-S will use all distinct combinations of [domains](#marksclusteraggregatedimensionsdomain) as the domain for the legends. 
      * <a name="marksclusterconfigpadangle" href="#marksclusterconfigpadangle">**`padAngle`**</a>: the amount of padding between pies in the `pie` mode. Defaults to 0.05 (radians). 
      * <a name="marksclusterconfigdotsizecolumn" href="#marksclusterconfigdotsizecolumn">**`dotSizeColumn`**</a>: a string which is the name of the field in the data that maps to the size of the dots in the `dot` mode. If not specified, all dots have the same size ([dotMaxSize](#marksclusterconfigdotmaxsize)).
      * <a name="marksclusterconfigdotsizedomain" href="#marksclusterconfigdotsizedomain">**`dotSizeDomain`**</a>: a two-number array which indicates the range of [dotSizeColumn](#marksclusterconfigdotsizecolumn). Must be present when [dotSizeColumn](#marksclusterconfigdotsizecolumn) is present. 
      * <a name="marksclusterconfigdotsizelegendtitle" href="#marksclusterconfigdotsizelegendtitle">**`dotSizeLegendTitle`**</a>: the title of the size legend for the `dot` mode. Defaults to `Point Size`. 
      * <a name="marksclusterconfigdotmaxsize" href="#marksclusterconfigdotmaxsize">**`dotMaxSize`**</a>: the maximum radius of the dots in the `dot` mode. Defaults to 15 pixels. 
      * <a name="marksclusterconfigdotcolorcolumn" href="#marksclusterconfigdotcolorcolumn">**`dotColorColumn`**</a>: a string which is the name of the field in the data that maps to the color of the dots in the `dot` mode. If not specified, all dots have the same color (`#38c2e0`).
      * <a name="marksclusterconfigdotcolordomain" href="#marksclusterconfigdotcolordomain">**`dotColorDomain`**</a>: an array of values which indicates the distinct values of [dotColorColumn](#marksclusterconfigdotcolorcolumn). Must be present when [dotColorColumn](#marksclusterconfigdotcolorcolumn) is present. 
      * <a name="marksclusterconfigdotcolorlegendtitle" href="#marksclusterconfigdotcolorlegendtitle">**`dotColorLegendTitle`**</a>: the title of the color legend for the `dot` mode. Defaults to `Point Color`. 

  * <a name="markshover" href="#markshover">**`hover`**</a>: hover marks are shown when the user mouses over a cluster mark. This component is optional. 
    * <a name="markshoverranklist" href="#markshoverranklist">**`rankList`**</a>: hover marks that show representative objects from a cluster. The ranking of objects is defined in [layout.z](#layoutz).  Cannot be specified together with [marks.hover.tooltip](#markshovertooltip). 
      * <a name="markshoverranklistmode" href="#markshoverranklistmode">**`mode`**</a>: either `tabular` which displays representative objects in a table, or `custom`, which is used to customize how objects are rendered, **required**. For `custom`, `bboxW` and `bboxH` must be specified in [marks.hover.rankList.config](#markshoverranklistconfig) indicating the size of the bounding box of an object. 
      * <a name="markshoverranklisttopk" href="#markshoverranklisttopk">**`topk`**</a>: an integer greater than 0, indicating how many representative objects are displayed upon hovering. This field is optional and defaults to 1.
      * <a name="markshoverranklistfields" href="#markshoverranklistfields">**`fields`**</a>: an array of fields that will be displayed in the `tabular` mode, **required** when [marks.hover.rankList.mode](#markshoverranklistmode) is `tabular`.
      * <a name="markshoverranklistcustom" href="#markshoverranklistcustom">**`custom`**</a>: the custom renderer for the `custom` mode, **required** when [marks.hover.rankList.mode](#markshoverranklistmode) is `custom`. 
      * <a name="markshoverranklistorientation" href="#markshoverranklistorientation">**`orientation`**</a>: the direction in which representative objects are positioned, could be either `horizontal` or `vertical`. This field is optional and defaults to `vertical`. 
      * <a name="markshoverranklistconfig" href="#markshoverranklistconfig">**`config`**</a>: a set of optional parameters for customizing the looks of the hover marks.
        * <a name="markshoverranklistconfigbboxw" href="#markshoverranklistconfigbboxw">**`bboxW`**</a>: the width of the bounding box of a `custom` hover mark. Required for the `custom` [mode](#markshoverranklistmode). 
        * <a name="markshoverranklistconfigbboxh" href="#markshoverranklistconfigbboxh">**`bboxH`**</a>: the height of the bounding box of a `custom` hover mark. Required for the `custom` [mode](#markshoverranklistmode).  

    * <a name="markshovertooltip" href="#markshovertooltip">**`tooltip`**</a>: shows simple tooltips about a cluster, instead of a ranked list of objects. Cannot be specified together with [marks.hover.rankList](#markshoverranklist). 
      * <a name="markshovertooltipcolumns" href="#markshovertooltipcolumns">**`columns`**</a>: an array of fields of the representative object to be displayed, **required**. The fields should be present in [data.columnNames](#datacolumnnames) if it is specified, or in the result returned by [data.query](#dataquery). 
      * <a name="markshovertooltipaliases" href="#markshovertooltipaliases">**`aliases`**</a>: an array of aliases for the fields specified in [columns](#markshovertooltipcolumns). Should have the same number of elements as [columns](#markshovertooltipcolumns). This field is optional and defaults to [marks.hover.tooltip.columns](#markshovertooltipcolumns).
    * <a name="markshoverboundary" href="#markshoverboundary">**`boundary`**</a>: hover marks that show the boundary of clusters. Can be either `bbox`, which shows the boundary as the boundingbox, or `convexhull`, which shows a polygonal enclosure of the cluster. 

    * <a name="markshoverselector" href="#markshoverselector">**`selector`**</a>: A D3/CSS selector string which helps identify what elements rendered by the [custom cluster renderer](#marksclustercustom) are hoverable. Note that to enable hovering for the custom cluster mode, your [custom cluster renderer](#marksclustercustom) should add a `g` variable which is an SVG `<g>` element and render everything as its direct child. What Kyrix-S does behind the scenes involves calling something like `g.selectAll("YOUR_SELECTOR").on("mouseover" ...)`. This field is optional and defaults to `*`.
* <a name="config" href="#config">**`config`**</a>: a set of optional _global_ parameters for customizing the SSV. 
  * <a name="configaxis" href="#configaxis">**`axis`**</a>: a boolean representing whether axes are displayed. Defaults to `false`. 
  * <a name="configxaxistitle" href="#configxaxistitle">**`xAxisTitle`**</a>: the title of the x axis. Defaults to [layout.x.field](#layoutxfield).
  * <a name="configyaxistitle" href="#configyaxistitle">**`yAxisTitle`**</a>: the title of the y axis. Defaults to [layout.y.field](#layoutyfield).
  * <a name="confignumlevels" href="#confignumlevels">**`numLevels`**</a>: number of zoom levels in the SSV. Defaults to 10.
  * <a name="configtoplevelwidth" href="#configtoplevelwidth">**`topLevelWidth`**</a>: width of the top level. Defaults to 1000.
  * <a name="configtoplevelheight" href="#configtoplevelheight">**`topLevelHeight`**</a>: height of the top level. Defaults to 1000. 
  * <a name="configzoomfactor" href="#configzoomfactor">**`zoomFactor`**</a>: zoom factor between adjacent levels. Defaults to 2. 
  * <a name="configmap" href="#configmap">**`map`**</a>: a boolean indicating whether an OpenStreetMap background is rendered. Defaults to true if [layout.geo](#layoutgeo) is present and false otherwise. 
  * <a name="confignumberformat" href="#confignumberformat">**`numberFormat`**</a>: a [D3 format specifier](https://github.com/d3/d3-format#locale_format) controlling how numbers are displayed in the SSV. Defaults to `~s` (decimal notation with an SI prefix, rounded to significant digits, trimming trailing zeros).

## A Note on Memory Consumption 
In the current release, Kyrix-S only works on a single node with sufficient main memory that can hold all data. To allocate memory to the kyrix container, run the following:
```
> sudo ./run-kyrix.sh --mavenopts -Xmx700m      # allocate 700MB memory to the kyrix container
```
if not specified, the default memory allocated is 512MB. Generally, if the size of raw data is X, you'll need to allocate 10X memory to the kyrix container. 

We do have a multi-node Kyrix-S that can scale to billions of objects. We are working on testing it more thoroughly and include it in a future release. Stay tuned!
