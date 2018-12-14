Kyrix offers a concise set of declarative primitives for creating scalable visualizations. This wiki serves as an API reference. Interested users can refer to our tutorial wiki for more details on the concepts and their relationships in the Kyrix declarative model. 

## Project 
<a name="pconstructor" href="#pconstructor">:paperclip:</a> **Project**(_name, config_file, viewport_width, viewportHeight_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L19 "Source")

Constructs a project object, which holds all information about an application. Parameters in the constructor are respectively the name of the project, name of the config file, and the width & height of the viewport (in number of pixels). 

<a name="paddcanvas" href="#paddcanvas">:paperclip:</a> _project_.**addCanvas**(_canvas_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L54 "Source")

Adds a [canvas](#cconstructor) to a project. 

<a name="paddjump" href="#addjump">:paperclip:</a> _project_.**addJump**(_jump_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L74 "Source")

Adds a [jump](#jconstructor) to a project. 

<a name="psaveproject" href="#psaveproject">:paperclip:</a> _project_.**saveProject**() [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L205 "Source")

Serializes a project into a JSON string, saves it in the database and sends it to the backend. If the backend is not running, Kyrix compiler will prompt an error that can be ignored. Note that after this function is called, Kyrix will create (if not existed) a database and a `project` table to store the serialized definitions of projects. The database name is specified in the config file. 

<a name="psetintial" href="#psetinitial">:paperclip:</a> _project_.**setInitialStates**(_initial_canvas, initial_viewport_x,  initial_viewport_y, initial_predicates_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L145 "Source")

Sets the initial states of a project, including an initial canvas (`initial_canvas`) to show when the app is first loaded, the canvas coordinates (`initial_viewport_x` and `initial_viewport_y`) of the top left-hand corner of the initial viewport, and an array (`initial_predicates`) of SQL predicates to filter the [transform](#tconstructor) of the [layers](#lconstructor) on the initial canvas. Consider the following example. 
```js
p.setInitialStates(employeeCanvas, 300, 400, ["age>30"]);
```
This enables the visualization user to first see a canvas showing employees older than 30. The canvas coordinates of the top lefthand corner of the viewport is at (300, 400). Kyrix compiler will prompt error if this is 

<a name="paddrenderingparam" href="#paddrenderingparam">:paperclip:</a> _project_.**addRenderingParams**(_rendering_params_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/index.js#L129 "Source")

Specifies rendering parameters that can be accessed by rendering functions, preprocess functions, etc. `rendering_params` should be a Javascript dictionary containing mappings names of parameters to things like int, string or functions. An example is [here](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js#L1). 


## Canvas
<a name="cconstructor" href="#cconstructor">:paperclip:</a> **Canvas**(_id, w, h, w_string, h_string_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Canvas.js#L8 "Source")

## Transform
<a name="tconstructor" href="#tconstructor">:paperclip:</a> **Transform**(_id, query, db, transformFunc, columnNames, separable_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Transform.js#L11 "Source")

## Layer
<a name="lconstructor" href="#lconstructor">:paperclip:</a> **Layer**(_transform, isStatic_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Layer.js#L6 "Source")

## Jump
<a name="jconstructor" href="#jconstructor">:paperclip:</a> **Jump**(_sourceCanvas, destCanvas, selector, viewport, predicates, type, name_) [<>](https://github.com/tracyhenry/Kyrix/blob/master/compiler/src/Jump.js#L12 "Source")
