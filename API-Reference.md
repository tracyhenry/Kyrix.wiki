Kyrix offers a concise set of declarative primitives for creating scalable visualizations. This wiki serves as an API reference. Users should refer to our [tutorial wiki](https://github.com/tracyhenry/Kyrix/wiki/Tutorial) for more details on the concepts and their relationships in the Kyrix declarative model. 

## Project 
<a name="pconstructor" href="#pconstructor">:link:</a> _**Project**(name, config_file, viewport_width, viewportHeight)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L19 "Source")

Constructs a project object, which holds all information about an application. Details on the arguments:
* `name`: the name of the project
* `config_file`: path to the [config file](https://github.com/tracyhenry/Kyrix/blob/master/INSTALL.md#setup-kyrix). The config file in the docker image is directly in the Kyrix folder. 
* `viewport_width`: the width of the viewport in number of pixels. The viewport size stays unchanged in a kyrix application. 
* `viewport_height`: the height of the viewport in number of pixels.

<a name="paddcanvas" href="#paddcanvas">:link:</a> _project.**addCanvas**(canvas)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L54 "Source")

Adds a [canvas](#canvas) to a project. 

<a name="paddjump" href="#addjump">:link:</a> _project.**addJump**(jump)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L74 "Source")

Adds a [jump](#jump) to a project. 

<a name="psaveproject" href="#psaveproject">:link:</a> _project.**saveProject**()_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L205 "Source")

Serializes a project into a JSON string, saves it in the database and sends it to the backend. If the backend is not running, Kyrix compiler will prompt an error that can be ignored. Note that after this function is called, Kyrix will create (if not existed) a database and a `project` table to store the serialized definitions of projects. The database name is specified in the config file. 

<a name="psetintial" href="#psetinitial">:link:</a> _project.**setInitialStates**(initial_canvas, initial_viewport_x,  initial_viewport_y, initial_predicates)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L145 "Source")

Sets the initial states of a project, including an initial canvas (`initial_canvas`) to show when the app is first loaded, the canvas coordinates (`initial_viewport_x` and `initial_viewport_y`) of the top left-hand corner of the initial viewport, and an array (`initial_predicates`) of SQL predicates to filter the [transform](#transform) of the [layers](#layer) on the initial canvas. Consider the following example. 
```js
p.setInitialStates(employeeCanvas, 300, 400, ["age>30"]);
```
This enables the visualization user to first see a canvas showing employees older than 30. The canvas coordinates of the top lefthand corner of the viewport is at (300, 400). Kyrix compiler will prompt error if this describe a viewport that is (partially) outside the initial canvas. 

<a name="paddrenderingparam" href="#paddrenderingparam">:link:</a> _project.**addRenderingParams**(rendering_params)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L129 "Source")

Specifies rendering parameters that can be accessed by rendering functions, transform functions, etc. `rendering_params` should be a JS object mapping names of parameters to things like int, string or functions. Note that the name of a function must have `_func` as a suffix. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js#L1). 


## Canvas
<a name="cconstructor" href="#cconstructor">:link:</a> _**Canvas**(id, w, h, w_string, h_string)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Constructs a canvas object. This constructor is passed in an `id` of the canvas, and width and height of the canvas (in number of pixels). The width (or height) can also optionally be specified by a SQL query (`w_string` and `h_string`) to the database. See [an example](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/nba.js#L49) here.

<a name="caddlayer" href="#caddlayer">:link:</a> _canvas.**addLayer**(layer)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Adds a [layer](#layer) to a canvas. Layers in a canvas are numbered from 0 in the order they are added. 

<a name="caddaxes" href="#caddaxes">:link:</a> _canvas.**addAxes**(axes)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Adds axes to the canvas. Note that this is for creating axes that will be dynamically updated as the viewport changes. Static axes can be created using static layers. 

`axes` is a JS function that is passed in an object containing some useful info (including canvas width&height, current viewport width&height, current predicates that filter the data of the canvas, rendering parameters, see [here](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/globalVar.js#L60) for exact naming), and returns an array of axis objects. 

An axis object is a JS object containing four fields: `dim` indicates the dimension (either `x` or `y`); `axis` is a [d3 axis object](https://github.com/d3/d3-axis#axisTop) indicating the orientation of the axis; `scale` is a [d3 scale object](https://github.com/d3/d3-axis#axis_scale) for specifying mapping from axes domain to visual range; `translate`: amount of translation of the axis relative to the top lefthand corner of the viewport. 

Axes will be rendered in the order they are in the returned array. An example is [here](https://github.com/tracyhenry/Kyrix/blob/mgh/compiler/examples/mgh/renderers.js#L18). 

## Transform
<a name="tconstructor" href="#tconstructor">:link:</a> _**Transform**(query, db, transform_func, schema, separable)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Transform.js#L11 "Source")

Constructs a transform object. Details on the arguments:
* `query`: the SQL query to fetch raw data;
* `db`: the DB name that `query` is run in. 
* `tranform_func`: a function that transforms SQL query result into desired format. It is passed in a row in the SQL query result, the width & height of the canvas, and the [rendering parameters](#paddrenderingparam), and returns a transformed row. Currently, you need to specify a new JS array `ret` at the beginning of the function body and return `Java.to(ret ,"java.lang.String[]")`. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/transforms.js#L5). This function can be specified as an empty string, which indicates that raw query results do not need to be "cooked" in anyway. 
* `schema`: an array of strings representing the names of the fields of the transformed records. 
* `separable`: a boolean representing whether `tranform_func` takes as input one row (separable) or all rows (non-separable) in the SQL query result. Right now the system only supports separable cases, so this argument has no effect. 

Users should clean/transform their data outside Kyrix if it's more convenient. 

## Layer
<a name="lconstructor" href="#lconstructor">:link:</a> _**Layer**(transform, is_static)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Layer.js#L6 "Source")

Constructs a layer object. `transform` is a transform object, which is used as the data source for rendering this layer. For static layers, `transform` can be specified as `null`. `is_static` is a boolean representing whether this layer is static or not. 

<a name="laddplacement" href="#laddplacement">:link:</a> _Layer.**addPlacement**(placement)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Layer.js#L23 "Source")

Associates a placement function with a _dynamic_ layer (do not call this function for static layers). This placement function calculates a bounding box for each row in the transform result of this layer, and should be specified as a JS object with four fields: `centroid_x`, `centroid_y`, `width` and `height`. Each of these fields can be either a constant or a column from the data transform result. To specify bounding boxes that span the entire canvas, a shortcut is to specify any of the fields as `full`. Some examples are [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/placements.js). 

<a name="laddrendering" href="#laddrendering">:link:</a> _Layer.**addRendering**(rendering)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Layer.js#L41 "Source")

Associates a rendering function with a layer. This rendering function is passed in the following:
- an HTML SVG element where the SVG visualizations are drawn. 
- a JS array containing a set of data rows. Each row is a JS object mapping field names (specified in the data transform of this layer) to data values. These data rows are all rows whose bounding boxes (specified in the placement function) intersect with the current viewport. So they are only a small part of all data on the current canvas. Note that a data value is typed string by default. So make sure to cast it to number format before assigning them to numeric visual properties.  
- a JS object containing some useful info. In addition to everything [here](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/globalVar.js#L60), there are also `viewportX` and `viewportY`, which are the current viewport coordinates (top left-hand corner). 

This rendering function should create SVG elements based on data rows, and does not return anything. There are several constraints on what this function should do:
* It should create a `<g>` element [at the beginning](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js#L58);
* It should use D3's data joins to bind data to visual elements. This is used later by the frontend to perform data-driven zooms. Note that the data bound to visual elements should be from the original input argument, you should not modify them in any way.

An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js#L57). 

## Jump
<a name="jconstructor" href="#jconstructor">:link:</a> _**Jump**(source_canvas, dest_canvas, type, optional_args)_ [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Jump.js#L12 "Source")

Creates a jump from the `source_canvas` to the `destination_canvas`. Details on the remaining arguments:

* `type`: type of this jump. Currently, Kyrix offers four types of jumps, namely `literal_zoom_in`, `literal_zoom_out` and `semantic_zoom`, `geometric_semantic_zoom`. Note that if you construct a semantic zoom, the zooming-back is automatically enabled.
* `optional_arg`: a JS object containing data-driven functions that customize a semantic zoom (or geometric semantic zoom). Geometric zooms do not need this argument. All these functions are passed in an input data row, as well as a JS object containing useful info in [here](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/globalVar.js#L60). More specifically, these functions include:
    * `selector`: a function that is passed in a data `row` and the `layer_id` (starting from 0) of the layer this row is on, and returns a boolean indicating whether visual objects to which `row` is bound to can trigger this jump. This argument is only needed for semantic zooms. For literal zooms, use an empty string `""` as a placeholder. 
    * `predicate`: a function that is passed in the data `row` bound to the visual object got clicked on the `source_canvas` (which we refer to as zooming record in the following), and returns an array of strings. The _i_-th element of the returned array is a SQL predicate used to select data of the _i_-th layer on the `destination_canvas`. This SQL predicate should make use of [schema](#tconstructor) specified in the data transform of the _i_-th layer. This function is optional and should be replaced by an empty string if it is not needed. 
    * `viewport`: a function that is passed in zooming record, and returns an array of integers representing the viewport location after the jump. To return a constant viewport, make the 1st element of the returned array `0`, and make the 2nd and 3rd elements respectively the `x` and `y` coordinates of the top lefthand corner of the viewport (using the coordinate system set up by the `destination_canvas`). To return a viewport centered at certain visual object, make the first element of the returned array `1`, followed by _L_ strings, each being a SQL predicate. _L_ is the number of layers on the `destination_canvas`. Exactly one of the _L_ strings should be non-empty, which should filter exactly one record on the corresponding layer. The new viewport will center at the center of the bounding box of that record. This function is only for semantic zooms. For literal zooms, use an empty string `""` as a placeholder. 
    * `name`: a function that is passed in the zooming record, and returns the name of this jump. This name is shown in the popover menu after the visualization user clicks on a visual object. This argument if optional. For semantic zooms, the default name for a jump is the ID of the `destination_canvas`. 

An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/nba.js#L85).