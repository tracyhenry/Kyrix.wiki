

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

# Author an SSV with Kyrix-S
An an extension, Kyrix-S interoperates with Kyrix through the [Project.addSSV](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#addssv) call. By passing a JSON specification of an SSV into `Project.addSSV`, you can add one SSV into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. For more details, please refer to the Kyrix API reference. We document how to specify an SSV in JSON in the following. 

## A Declarative Grammar for SSVs
There are several components in this grammar, some of which have subcomponents. Here we provide a detailed description. 

* `data`
  This component defines the data being visualized. 
  * `query`
    A SQL query to fetch data for the SSV. Each record in the query result should correspond to one object in the scatterplot. 
  * `db`
  The database in which `data.query` should be run.
  * `columnNames`
  An optional array specifying the field names for the query results. This is used in specifying [layout](#layout)-related information or [tooltips](#markshovertooltip). If not specified, Kyrix-S will use the column names returned by the database. 
* `layout`
  This component controls the placement of the marks in the multi-scale zooming space. 
  * `x`
    This subcomponent defines the horizontal axis of the SSV.
	* `field`
	A quantitative field in the query result that maps to the horizontal axis of the SSV. This should be one of [`data.columnNames`](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* `extent`
	An optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of `x.field` will be used as the visible range. 
    
  * `y`
     This subcomponent defines the vertical axis of the SSV.
	* `field`
	A quantitative field in the query result that maps to the vertical axis of the SSV. This should be one of [`data.columnNames`](#datacolumnnames) (if specified), or one of the column names returned in the query results by the database. 
	* `extent`
	An optional two-number array `[a, b]` indicating the visible range of the field. `a` can be larger than `b`. If not specified, min/max value of `x.field` will be used as the visible range. 

  * `z`
    This component defines how objects are distributed across zoom levels. 
    * `field`
    A quantitative field in the query result which indicates that distribution of objects across zoom levels is based on ranking of this field. 
    * `order`
    Can be either `asc` or `desc`, indicating that the smaller/larger `field` is, the more likely that an object will appear on top zoom levels. 
  * `overlap`
  A number between 0 and 1 indicating how much overlap between objects is desired, with 0 meaning arbitrary overlap is allowed and 1 meaning **no** overlap is allowed. Note that this only sets the _lower bound_ on the amount of overlap. Kyrix-S will space the objects more if visual density becomes too high in some regions. 