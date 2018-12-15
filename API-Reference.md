Kyrix offers a concise set of declarative primitives for creating scalable visualizations. This wiki serves as an API reference. Interested users can refer to our tutorial wiki for more details on the concepts and their relationships in the Kyrix declarative model. 

## Project 
<a name="pconstructor" href="#pconstructor">:pencil:</a> **Project**(_name, config_file, viewport_width, viewportHeight_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L19 "Source")

Constructs a project object, which holds all information about an application. Details on the arguments:
* `name`: the name of the project
* `config_file`: path to the [config file](https://github.com/tracyhenry/Kyrix/blob/master/INSTALL.md#setup-kyrix). The config file in the docker image is directly in the Kyrix folder. 
* `viewport_width`: the width of the viewport in number of pixels. The viewport size stays unchanged in a kyrix application. 
* `viewport_height`: the height of the viewport in number of pixels.

<a name="paddcanvas" href="#paddcanvas">:pencil:</a> _project_.**addCanvas**(_canvas_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L54 "Source")

Adds a [canvas](#cconstructor) to a project. 

<a name="paddjump" href="#addjump">:pencil:</a> _project_.**addJump**(_jump_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L74 "Source")

Adds a [jump](#jconstructor) to a project. 

<a name="psaveproject" href="#psaveproject">:pencil:</a> _project_.**saveProject**() [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L205 "Source")

Serializes a project into a JSON string, saves it in the database and sends it to the backend. If the backend is not running, Kyrix compiler will prompt an error that can be ignored. Note that after this function is called, Kyrix will create (if not existed) a database and a `project` table to store the serialized definitions of projects. The database name is specified in the config file. 

<a name="psetintial" href="#psetinitial">:pencil:</a> _project_.**setInitialStates**(_initial_canvas, initial_viewport_x,  initial_viewport_y, initial_predicates_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L145 "Source")

Sets the initial states of a project, including an initial canvas (`initial_canvas`) to show when the app is first loaded, the canvas coordinates (`initial_viewport_x` and `initial_viewport_y`) of the top left-hand corner of the initial viewport, and an array (`initial_predicates`) of SQL predicates to filter the [transform](#tconstructor) of the [layers](#lconstructor) on the initial canvas. Consider the following example. 
```js
p.setInitialStates(employeeCanvas, 300, 400, ["age>30"]);
```
This enables the visualization user to first see a canvas showing employees older than 30. The canvas coordinates of the top lefthand corner of the viewport is at (300, 400). Kyrix compiler will prompt error if this describe a viewport that is (partially) outside the initial canvas. 

<a name="paddrenderingparam" href="#paddrenderingparam">:pencil:</a> _project_.**addRenderingParams**(_rendering_params_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L129 "Source")

Specifies rendering parameters that can be accessed by rendering functions, preprocess functions, etc. `rendering_params` should be a Javascript dictionary containing mappings names of parameters to things like int, string or functions. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js#L1). 


## Canvas
<a name="cconstructor" href="#cconstructor">:pencil:</a> **Canvas**(_id, w, h, w_string, h_string_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Constructs a canvas object. This constructor is passed in an `id` of the canvas, and width and height of the canvas (in number of pixels). The width (or height) can also optionally be specified by a SQL query (`w_string` and `h_string`) to the database. See [an example](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/nba.js#L49) here.

<a name="cconstructor" href="#cconstructor">:pencil:</a> _canvas_.**addLayer**(_layer_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Adds a [layer](#lconstructor) to a canvas.

<a name="cconstructor" href="#cconstructor">:pencil:</a> _canvas_.**addAxes**(_axes_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

Adds axes to the canvas. Note that this is for creating axes that will be dynamically updated as the viewport changes. Static axes can be created using static layers. `axes` is a function that is passed in the width and height of the canvas, and returns an array of axis objects. An axis object is a Javascript dictionary containing four fields: `dim` indicates the dimension (either `x` or `y`); `axis` is a [d3 axis object](https://github.com/d3/d3-axis#axisTop) indicating the orientation of the axis; `scale` is a [d3 scale object](https://github.com/d3/d3-axis#axis_scale) for specifying mapping from axes domain to visual range; `translate`: amount of translation of the axis relative to the top lefthand corner of the viewport. 

Axes will be rendered in the order they are in the returned array. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/lZoomScatterPlot/renderers.js#L17).

## Transform
<a name="tconstructor" href="#tconstructor">:pencil:</a> **Transform**(_id, query, db, transform_func, schema, separable_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Transform.js#L11 "Source")

Constructs a transform object. Details on the arguments:
* `id`: a string identifier of this transform;
* `query`: the SQL query to fetch raw data;
* `db`: the DB name that `query` is run in. 
* `tranform_func`: a function that transforms SQL query result into desired format. It is passed in a row in the SQL query result, the width & height of the canvas, and the [rendering parameters](#paddrenderingparam), and returns a transformed row. Currently, you need to specify a new JS array `ret` at the beginning of the function body and return `Java.to(ret ,"java.lang.String[]")`. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/transforms.js#L6). 
* `schema`: an array of strings representing the names of the fields of the transformed records. 
* `separable`: a boolean representing whether `tranform_func` takes as input one row (separable) or all rows (non-separable) in the SQL query result. Right now the system only supports separable cases, so this argument has no effect. 

Users should clean/transform their data outside Kyrix if it's more convenient. 

## Layer
<a name="lconstructor" href="#lconstructor">:pencil:</a> **Layer**(_transform, isStatic_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Layer.js#L6 "Source")

## Jump
<a name="jconstructor" href="#jconstructor">:pencil:</a> **Jump**(_sourceCanvas, destCanvas, selector, viewport, predicates, type, name_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Jump.js#L12 "Source")
