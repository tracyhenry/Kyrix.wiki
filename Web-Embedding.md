
# Integrating a Kyrix App into Your Web App
The Kyrix front-end produces a simple SVG visualization. You might want to integrate that SVG into another web application for various kinds of purposes. For example, you might want:
* custom controls for pan & zoom (e.g. arrow keys for panning, plus/minus keys for zooming); 
* HTML filters to highlight objects on the canvas;
* an HTML table showing game stats getting updated when the Kyrix NBA app jumps to another game;
* and more...

To facilitate such integration, we have provided a set of APIs for your web application to embed and interact with a Kyrix application. See documentation below for setup instructions and API references.

## First Step - Importing Dependent JS/CSS Files
To correctly render a Kyrix app in your web application, you need to import dependency files. Specifically, you need to import the following JS/CSS files:
* A JS file that bundles all Kyrix front-end code. To get this file, run the following commands:
    ```
    $ cd front-end/js
    $ cat embed/API.js globalVar.js jump.js jumpAnimation.js parameter.js staticLayers.js zoom.js zoomButton.js pageOnLoad.js dynamicLayers.js > embed/all.js
    $ cd embed/
    $ rollup -c    # requires rollup (https://www.npmjs.com/package/rollup) to be installed (e.g. `npm install -g rollup`).
    ```
    You will then find `kyrix.js` in `front-end/js/embed`. Importing this file will expose a global namespace `kyrix`, which contains a set of APIs for embedding and interacting with a kyrix visualization (described in the following). 
* Other JS dependencies: see [here](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/index.html#L18-L24)
* CSS dependencies: see [here](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/index.html#L4-L17)

See example imports in [this example](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/embed/example_usmap.html). In the future, we plan to package all needed JS files into one big JS file and have it served online. 

## Putting your Kyrix Vis into a `<div>`
Suppose you have a Kyrix back-end running at 127.0.0.1:8000 and serving a Kyrix app of your choice. By running `kyrix.initializeApp("http://127.0.0.1:8000", div)`, you can put the SVG visualization of that Kyrix app into `div`, which can be any div in your web application. 

See below for complete API references. 

## Two Examples
We provide two examples based on the [NBA application](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/nba) and the [USMap application](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/USMap). To run these two examples, you need to have the corresponding Kyrix application running, and change the server URL in the following two files: [example_nba.html](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/embed/example_nba.html) and [example_usmap.html](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/embed/example_usmap.html). Afterwards, you can just open the HTML file in a browser and start interacting with both the Kyrix vis and any HTML elements you can see. 

## API References
<a name="initialapp" href="#initialapp">:link:</a> kyrix._**initializeApp**(serverAddr, div)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L3 "Source")

Attaches to `div` an `<svg>` element showing the kyrix app at `serverAddr`. `serverAddr` must start with `http` or `https`. `div` should be an HTML `<div>` element. Returns a JS promise that resolves when the `<svg>` is loaded (note - not necessarily rendered). 

<a name="getrenderdataoflayer" href="#getrenderdataoflayer">:link:</a> kyrix._**getRenderDataOfLayer**(viewId, layerId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L77 "Source")

Returns the current data items of layer `layerId` of the canvas in view `viewId`. 

<a name="getrenderdata" href="#getrenderdata">:link:</a> kyrix._**getRenderData**(viewId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L67 "Source")

Returns the current data items in view `viewId`. The returned object is an array with length equal to the number of layers in the canvas. The _i_-th element in the array is an array of data items of layer _i_ of the current canvas in view `viewId`. This is a shortcut to calling [_getRenderDataOfLayer_](#getrenderdataoflayer) on all layers. 

<a name="on" href="#on">:link:</a> kyrix._**on**(evt, viewId, callback)_ [<>]( https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L145 "Source")

Registers a callback listener `callback` when an event of type `evt` happens in view `viewId`. `evt` can be one of the following: `pan`, `zoom`, `jumpstart` or `jumpend`. You can use aliases to register callbacks of the same type, e.g. `pan.one`, `pan.two`, etc. 
`jumpstart` listeners are called before the jump is started. `jumpend` listeners are called after the jump is completed. `callback` can be arbitrary JS functions. If `callback` is not specified, returns the current listener, if any. If `callback` is `null`, removes the current listener. `jumpstart` and `jumpend` callbacks can both take in an argument `jump` which is a "jump object" containing some useful information about the current jump.

<a name="getglobalvardictionary" href="#getglobalvardictionary">:link:</a> kyrix._**getGlobalVarDictionary**(viewId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L231 "Source")

Returns a dictionary containing useful status variables of view `viewId`. In the returned dictionary, there are the following:

* `curCanvas`: an object containing lots of useful information about the current canvas (e.g. width, height, layers, etc);
* `curJump`: an array of jump objects;
* `curStaticData`: an array of arrays of data items of static layers in the current canvas. The _i_-th array is non-empty only if the _i_-th layer of the current canvas is static. 
* `initialViewportX`: the initial x canvas coordinate of the top-lefthand corner of the initial viewport;
* `initialViewportY`: the initial y canvas coordinate of the top-lefthand corner of the initial viewport;
* `viewportWidth`: the width of the view `viewId`;
* `viewportHeight`: the height of the view `viewId`;

<a name="triggerpan" href="#triggerpan">:link:</a> kyrix._**triggerPan**(viewId, panX, panY)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L44 "Source")

Programmatically pans in view `viewId`. The amount of panning along the X (Y) axis  is `panX` (`panY`) pixels. 

<a name="triggerjump" href="#triggerjump">:link:</a> kyrix._**triggerJump**(viewId, selector, layerId, jumpId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L206 "Source")

Programmatically triggers a jump. `selector` is a CSS selector selecting one HTML node that the "user" clicks on. If multiple nodes qualify, the first one is used. `selector` can also simply be the HTML node (which can be retrieved by [_displayOnlyFilteredNodes_](#displayonlyfilterednodes), for example). `LayerId` is the layer that this node is in. `jumpId` is the index of the jump (which can be looked up in [_getGlobalVarDictionary_](#getglobalvardictionary)). 

<a name="triggerpredicate" href="#triggerpredicate">:link:</a> kyrix._**triggerPredicate**(viewId, predDict)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L235 "Source")

Reloads view `viewId` using a new set of predicates as specified by `predDict`. `predDict` is a JS object mapping from layer ids (e.g. `layer0` or`layer3`) to binary AND/OR/EQ expression trees. See [Project.setInitialStates](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#psetinitial) for an example of `predDict`. 

<a name="rerender" href="#rerender">:link:</a> kyrix._**reRender**(viewId, layerId, additionalArgs)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L172 "Source")

Re-runs the rendering function of layer `layerId` of the canvas in view `viewId` with additional arguments `additionalArgs` (will be merged with [`args`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#caddaxes)). 

<a name="getobjectdata" href="#getobjectdata">:link:</a> kyrix._**getObjectData**(viewId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L84 "Source")

Returns all data items bound to the HTML nodes in view `viewId`. The returned object is an array with length equal to the number of layers in the canvas. The _i_-th element in the array is an array of data items of layer _i_ of the current canvas in view `viewId`. This is a shortcut to calling [_getObjectDataOfLayer_](#getobjectdataoflayer) on all layers. 

<a name="getobjectdataoflayer" href="#getobjectdataoflayer">:link:</a> kyrix._**getObjectDataOfLayer**(viewId, layerId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L93 "Source")

Returns all data items bound to the HTML nodes in layer `layerId` of the canvas in view `viewId`. The returned data items differ from those returned by [_getRenderDataOfLayer_](#getrenderdataoflayer) in cases where the rendering function binds something other than the original input data items to HTML nodes. For example, some rendering functions aggregate original input data items into another set of data items, which are further bound to HTML nodes.

<a name="filterednodes" href="#filterednodes">:link:</a> kyrix._**filteredNodes**(viewId, layerId, filterFunc)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L7 "Source")

Returns all HTML nodes in layer `layerId` of the canvas in view `viewId` that pass a filter function `filterFunc`.`filterFunc` should receive the data bound to an HTML node, and returns whether this node passes the filter. 

<a name="setfilterednodesopacity" href="#setfilterednodesopacity">:link:</a> kyrix._**setFilteredNodesOpacity**(viewId, layerId, filterFunc, opacity)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L19 "Source")

Sets the opacity to `opacity` (between 0 and 1) for all HTML nodes in layer `layerId` of the canvas in view `viewId` that pass a filter function `filterFunc`, and returns all HTML nodes that pass the filter. `filterFunc` should receive the data bound to an HTML node, and returns whether this node passes the filter. 

<a name="displayonlyfilterednodes" href="#displayonlyfilterednodes">:link:</a> kyrix._**displayOnlyFilteredNodes**(viewId, layerId, filterFunc)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L27 "Source")

Displays only HTML nodes in layer `layerId` of the canvas in view `viewId` that pass a filter function `filterFunc`, and returns all visible HTML nodes in this layer. `filterFunc` should receive the data bound to an HTML node, and returns whether this node passes the filter.

<a name="getcurrentcanvasid" href="#getcurrentcanvasid">:link:</a> kyrix._**getCurrentCanvasId**(viewId)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L40 "Source")

Returns the id of the current canvas in view `viewId`. 

<a name="getviewsvg" href="#getviewsvg">:link:</a> kyrix._**getViewSvg**(viewId)_ [<>]( https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L110 "Source")

Returns an HTML `<svg>` element that is the root HTML node of view `viewId`. 

<a name="getmainsvg" href="#getmainsvg">:link:</a> kyrix._**getMainSvg**(viewId, layerId)_ [<>]( https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L114 "Source")

Returns an HTML `<svg>` element that is the root HTML node of layer `layerId`of the canvas in view `viewId`. 

<a name="getcurrentviewport" href="#getcurrentviewport">:link:</a> kyrix._**getCurrentViewport**(viewId)_ [<>]( https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L121 "Source")

Returns the viewport location of view `viewId`. The returned object has four fields:
* `vpX`: the x canvas coordinate of the top-lefthand corner of the viewport;
* `vpY`: the y canvas coordinate of the top-lefthand corner of the viewport;
* `vpW`: the width of the view `viewId`;
* `vpH`: the height of the view `viewId`;

<a name="addrenderingparameters" href="#addrenderingparameters">:link:</a> kyrix._**addRenderingParameters**(params)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L221 "Source")

Adds additional parameters `params` into the rendering parameters of the current Kyrix application. `params` will be seen as a JS dictionary, and will be merged with the current rendering parameter dictionary. 

<a name="getrenderingparameters" href="#getrenderingparameters">:link:</a> kyrix._**getRenderingParameters**(params)_ [<>](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/front-end/js/embed/API.js#L227 "Source")

Returns the rendering parameters of the current Kyrix application. 
