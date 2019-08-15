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
    $ cat embed/API.js globalVar.js jump.js parameter.js staticLayers.js zoom.js zoomButton.js pageOnLoad.js dynamicLayers.js > embed/all.js
    $ cd embed/
    $ rollup -c'    # requires rollup (https://www.npmjs.com/package/rollup) to be installed (e.g. `npm install rollup`).
    ```
    You will then find `kyrix.js` in `front-end/js/embed`. Importing this file will expose a global namespace `kyrix`, which contains a set of APIs for embedding and interacting with a kyrix visualization (described in the following). 
* `D3.js`, `GPU.js` and `jQuery`: see [here](https://github.com/tracyhenry/Kyrix/blob/3df06d27893253580636a2e22376b19cf227b48e/front-end/index.html#L14-L17)
* `Bootstrap`, `Google Font` and Kyrix CSS files: see [here](https://github.com/tracyhenry/Kyrix/blob/3df06d27893253580636a2e22376b19cf227b48e/front-end/index.html#L4-L13)

See example imports in [this example](https://github.com/tracyhenry/Kyrix/blob/master/front-end/js/embed/example_usmap.html). In the future, we plan to package all needed JS files into one big JS file and have it served online. 

## Getting a `<div>` Containing your Kyrix Vis
Suppose you have a Kyrix back-end running at 127.0.0.1:8000 and serving a kyrix app of your choice. By running `kyrix.initializeApp("http://127.0.0.1:8000")`, you can get a `<div>` which contains an SVG with the desired Kyrix visualization. Then simply put the vis wherever you'd like to in your web app. 

See the next section for the complete API references. 

## Embedding API References
