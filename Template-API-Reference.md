Here we document the template APIs offered by Kyrix, which enable concise authoring of common visualizations (*__in typically a few 10s of lines of JSON__*). 

Note that SSV APIs are more complicated, and thus are documented in a [separate wiki](https://github.com/tracyhenry/Kyrix/wiki/Kyrix%E2%80%90S-API-Reference). 

# US Choropleth Maps
<!--
As an extension, Kyrix-S interoperates with Kyrix through the [Project.addSSV](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddssv) call. By passing a JSON specification of an SSV into `Project.addSSV`, you can add one SSV into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. For more details, please refer to the Kyrix API reference. We document how to specify an SSV in JSON down below. 

## A Declarative Grammar for SSVs
There are several components in this grammar, some of which have subcomponents. Here we provide a detailed description. 

* <a name="data" href="#data">**`data`**</a>: defines the data being visualized. 
  *  <a name="dataquery" href="#dataquery">**`query`**</a>: a SQL query to fetch data for the SSV. Each record in the query result should correspond to one **base object** in the scatterplot, regardless of whether the SSV shows aggregated information. For example, if the SSV shows aggregated circles of NBA games, the query should select NBA games. Do not worry about the aggregation, which is handled by Kyrix-S. The query should not contain "LIMIT". 

  *  <a name="datadb" href="#datadb">**`db`**</a>: the database in which `data.query` should be run.
  *  <a name="datacolumnnames" href="#datacolumnnames">**`columnNames`**</a>: an optional array specifying the field names for the query results. This is used in specifying [layout](#layout)-related information, [aggregation](#marksclusteraggregate) or [tooltips](#markshovertooltip). If not specified, Kyrix-S will use the column names returned by the database. 
* <a name="layout" href="#layout">**`layout`**</a>: controls the placement of the marks in the multi-scale zooming space. 
  * <a name="layoutx" href="#layoutx">**`x`**</a>: defines the horizontal axis of the SSV.
     * <a name="layoutxfield" href="#layoutxfield">**`field`**</a>: a quantitative field in the query result that maps to the horizontal axis of the SSV. This should be one of [`data.columnNames`](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* <a name="layoutxextent" href="#layoutxextent">**`extent`**</a>: an optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of `x.field` will be used as the visible range. 
  * <a name="layouty" href="#layouty">**`y`**</a>: defines the vertical axis of the SSV.
	* <a name="layoutyfield" href="#layoutyfield">**`field`**</a>: a quantitative field in the query result that maps to the vertical axis of the SSV. This should be one of [`data.columnNames`](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* <a name="layoutyextent" href="#layoutyextent">**`extent`**</a>: an optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of `x.field` will be used as the visible range. 
-->