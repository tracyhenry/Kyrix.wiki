
This tutorial serves as quick intro of how to run and develop a kyrix application.

# Running Example Kyrix Applications
After following the [installation instructions](https://github.com/tracyhenry/kyrix#installation-instructions-for-the-impatient), you will be able to interact with a Kyrix application showing NBA basketball data. Now let's try running another version of this application, which has two coordinated views:
```
> cp docker-scripts/compile.sh compiler/examples/nba_cmv/compile.sh   # copy the compile script 
> cd compiler/examples/nba_cmv                                        # go to the app directory
> chmod +x compile.sh                                                 # make the compile script executable
> sudo ./compile.sh nba_cmv.js                                        # compile the application
```

Then it's time to see a more different one which shows the crime rates in the United States:
```
> wget https://www.dropbox.com/s/youvfap909mk1m3/usmap_db_psql.sql     # download data
> sudo ./docker-scripts/load-sql.sh usmap_db_psql.sql --dbname usmap   # load data into the database
                                                                       # must be run in root folder
> cp docker-scripts/compile.sh compiler/examples/USMap/compile.sh      # copy the compile script
> cd compiler/examples/USMap                                           # go to the app directory
> chmod +x compile.sh                                                  # make the compile script excutable
> sudo ./compile.sh USMap.js                                           # compile the application
```

More example applications and their data can be found [here](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples). See [Loading your data](#loading-data-into-docker-container) section for more instructions on how to load different data sources into the database. You can run `./run-kyrix.sh --help` to see more options provided by the script. 



# Declarative Authoring
<p align="center">
<img src="https://live.staticflickr.com/65535/49924508172_3ca28691cd_b.jpg" width = "800"/>
</p>

One great thing about Kyrix is the declarative authoring in Javascript. Declarative design hides from you complex execution details such as frontend rendering and backend data fetching logic, and allows you to stay focused on designing your application. We describe this declarative model in the following. 

Kyrix declarative model has a concise set of abstractions, as shown in the figure above. The most important notion is a _**canvas**_, which can be seen as a "zoom level". Canvases are connected by _**jumps**_, which enable zooming in/out between canvases. 

A canvas is composed of one or more overlaid _**layers**_, which can be thought of as layers in PhotoShop or Adobe Illustrator. Each layer is associated with a SQL query, the result of which is passed in the _**rendering function**_ and _**placement function**_ of this layer.  

A Kyrix visualization has one or more _**views**_. A view is effectively a "window" through which you can see canvases. Different views can be linked with some type of coordination, which is also defined using the "jump" notion. 
<!--
### View
A view is defined by its size and location on the screen. You can specify what canvas to show in the view when the application is first loaded. 

### Canvas and Layer
When specifying a canvas, you need to [indicate its width and height](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#cconstructor). This sets up a shared rectangular coordinate system for its layers. The top left-hand corner of the canvas is (0, 0), while the bottom right-hand corner of the canvas is (_w_, _h_). For any dimension, if the size of the canvas is larger than the viewport size, panning is automatically enabled in that dimension.

Each layer is associated with a data transform, a rendering function and a placement function. These notions are described in detail in the following. 

### Data Transform
A data transform object can be seen as the data source for a layer and has two main components: a SQL query that fetches raw data and an _optional_ transform function that "cooks" raw data into desired format. The result of the data transform is used as input to both rendering and placement functions. 

### Rendering Function
Rendering function converts data transform results to geometries on the screen. Currently, this is specified using a D3 script. 

### Placement function
Placement function specifies for each row in the transform result, a bounding rectangle representing where in the canvas coordinates system this row will appear. This is an additional piece of information for the backend to perform fast data fetching. Roughly speaking, the backend will fetch rows whose bounding boxes intersect with the viewport. 

### Jump
A jump can be simply constructed by a source canvas and a destination canvas. It can also be customized in many ways. 
-->
See the [API reference](https://github.com/tracyhenry/Kyrix/wiki/API-Reference) for the exact syntax of the declarative model. 

# An example
<p align="center">
<img src="https://media.giphy.com/media/LSoUc3oBfbTa484WEy/giphy.gif" width = "900"/>
</p>

This example has two views with coordinated `loading` and `selection`, and a couple canvases connected by semantic zooms. 

### Four files
For this basketball app, we write the spec in four files:

* [`nba_cmv.js`](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba_cmv/nba_cmv.js): this file has definitions of projects, views, canvases, layers and jumps. 
* [`transforms.js`](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/transforms.js): this file defines all data transform objects. 
* [`renderers.js`](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/renderers.js): rendering functions of all layers are in this file. 
* [`placements.js`](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/nba/placements.js): this file has all placement functions defined. 

Examples in the [example folder](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples) all follow this four-file format, which we believe is good separation of the thinking process when writing a Kyrix app. We have provided templates of these four files [here](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/template). 

# Loading Data into Docker Container
To move beyond the example applications, you need to load custom data into the Postgres container (`kyrix_db_1`). We provide useful scripts that let you load either a csv file or a Postgres SQL dump using one command. 

### Loading CSV
```
./docker-scripts/load-csv.sh CSV_FILE [OPTIONS]
```

Here, CSV_FILE is the name of a csv file. OPTIONS allow you to specify the Postgres database name and table name where your data is loaded, as well as the delimiter of your csv file. Without OPTIONS, both database name and table name will default to the name of your csv file. Make sure that your CSV file contains proper header names that are [good for Postgres](http://etutorials.org/SQL/Postgresql/Part+I+General+PostgreSQL+Use/Chapter+3.+PostgreSQL+SQL+Syntax+and+Use/PostgreSQL+Naming+Rules/). An example:
```
./docker-scripts/load-csv.sh nba_celtics.csv --dbname nba --tablename celtics --delimiter "\t"
```
will load the data in `nba_celtics.csv` (which uses tab as delimiter) into table `celtics` in the database `nba`. 

Note that this script has no type inference and every column is typed `TEXT`. To do more sophisticated csv loading, consider the following strategy:
* copy your csv file into docker container using [docker cp](https://docs.docker.com/engine/reference/commandline/cp/);
* create your database tables manually by connecting to the Postgres instance as above;
* load your csv using [Postgres COPY](https://www.postgresql.org/docs/10/sql-copy.html). 

### Loading SQL Dump
```
./docker-scripts/load-sql.sh SQL_DUMP_FILE [OPTIONS]
```
Here, SQL_DUMP_FILE is the name of a Postgres sql dump file. OPTIONS allow you to specify the Postgres database name. Without OPTIONS, the database name will default to the name of your sql dump file. An example:
```
./docker-scripts/load-sql.sh forest_dump.sql --dbname forest
```

### Inspect what's loaded
It is often useful to connect to the Postgres instance to see what's actually being loaded. To do so, run the following commands to start an interactive Psql shell in container `kyrix_db_1` (see [here](https://github.com/tracyhenry/Kyrix/wiki/Docker-Config-Details) for more details of Kyrix docker configs):
```
> docker exec -it kyrix_db_1 /bin/sh                          # a shell session into the db container
> psql postgresql://postgres:kyrixftw@localhost/postgres      # log into the postgres instance
> \list                                                       # see the list of databases
> \c dbname                                                   # connect to one database
> \d                                                          # see the list of tables
> \d tablename                                                # see the schema of a table
> select * from tablename;                                    # see what's in a table
```



# Typical Workflow to Create a Kyrix App

### Developing locally with Docker containers running
We recommend using our docker images to start a Kyrix backend to avoid running into weird errors with manual installation. However, we do not recommend writing Kyrix specifications inside the containers since it's slower and you are most likely more used to your local environment. 

To assist you in developing locally, we provide an automated script ([`docker-scripts/compile.sh`](https://github.com/tracyhenry/Kyrix/blob/master/docker-scripts/compile.sh)) to help you compile your Kyrix specs inside the containers. Simply copy this script to the directory where all your Kyrix specs are in, then run it as the following (you may have to make it executable first, e.g. `chmod +x compile.sh`):
```
sudo ./compile.sh app.js [OPTIONS]
```
`app.js` is where you [construct the project object](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#pconstructor) and call [`project.saveProject()`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#psaveproject). This will send a REST request to the Kyrix back-end (in container `kyrix_kyrix_1`) which will then save the specifications in the database container (`kyrix_db_1`). `OPTIONS` is either `-f` (force computing indexes) or `-s` (skip index computations). 

Note that this script will put your JS specs files under `/kyrix/compiler/examples/user_app/` in the `kyrix_kyrix_1` container. So make sure that any relative paths to files (e.g. require modules) follow this structure. 

When you first start the containers, the Kyrix backend (in `kyrix_kyrix_1`) is by default serving the example NBA application. After you compile your spec, the backend will start serving your app. To see your app, simply go to localhost:8000. 

### Debugging 
Generally, there are three types of errors: compiler errors, frontend errors and backend errors. Compiler errors can be relatively easily fixed with the help of error messages after running `sudo ./compile.sh app.js`.

Frontend errors are typically notified by your browser's console. A good iterative way to debug them is to compile the project every time you modify the rendering function and then refresh the browser. Note that only modifying a rendering function will not trigger a recomputation of indexes. Another way would be to embed your rendering function into an HTML file, and use some sample data to see if it looks correct. 

There are two ways to use the browse console to deal with front-end errors. First, Kyrix exposes a global variable called `globalVar`. You can access many useful information by typing this variable in the console. Most frequently, you'll want to inspect the information about a specific view, e.g., `globalVar.views[YOUR_VIEW_ID]`. Second, you can jump to the source of a rendering function by typing `globalVar.views[YOUR_VIEW_ID].curCanvas.layers[LAYER_ID].rendering.parseFunction()`, and then double-clicking on the generated function. You can then set breakpoints. 

Backend errors are trickier to debug right now. The most common type of backend errors are database-related, e.g., the data isn't loaded, the column names specified do not exist, etc. If there is an error occurred during either indexing or serving, the backend will continue to run, allowing you to trial and error. 

### Skipping reindexing
Every time you run `./compile.sh app.js`, the backend [decides](https://github.com/tracyhenry/Kyrix/blob/e724c2f6469f77130fbc19a71ffa794ad4bc8b3b/back-end/src/main/java/server/ProjectRequestHandler.java#L118) if the difference between your new spec and the previous one requires recomputing the DB indexes. Things that can trigger a recomputation include modifying the data transforms, adding or deleting layers, etc. 

For large datasets, recomputation can take a fair amount of time. We are working on ways to reduce this turnaround time. Stay tuned. _**When you know indexing recomputation is unnecessary**_, run `./compile.sh app.js -s` to skip recomputation. 

### Forcing reindexing
Note that Kyrix is (currently) unable to detect changes in the database. So if the data corresponding to one canvas is updated, you need to force the backend to recompute the index. To do so, run `./compile.sh app.js -f`. 

# A List of Commonly Used Commands
|                                           Command                                           |                                                                                         Description                                                                                         |
|:-------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|                                     `docker-compose up`                                     |                                                                   Start Kyrix docker containers, run under root directory.                                           |                       
|                   `./docker-scripts/load-csv.sh CSV_FILE [OPTIONS]`                         | Load a csv file into the Postgres instance. See descriptions above. |
|                   `./docker-scripts/load-sql.sh SQL_FILE [OPTIONS]`                         | Load a Postgres SQL dump file into the Postgres instance. See descriptions above. |
|                                        `./compile.sh app.js`                                        | Compile your app and send it to the Kyrix backend if there is no error. The Kyrix backend will compare the current specification with the previous one to decide if re-indexing is needed.  |
|                                       `./compile.sh app.js -s`                                      |                                      Compile your app and send it to the Kyrix backend if there is no error. The Kyrix backend will skip re-indexing.                                       |
|                                       `./compile.sh app.js -f`                                      |                                      Compile your app and send it to the Kyrix backend if there is no error. The Kyrix backend will force re-indexing.                                      |
|                                    `docker-compose build`                                   |                         Rebuild docker containers. Run every time there are changes to Kyrix code (e.g. a git pull to fetch latest code). Run under root directory.                         |
|                           `docker exec -it kyrix_kyrix_1 /bin/sh`                           |                                                                        Get a shell into the Kyrix backend container.                                                                        |
|                             `docker exec -it kyrix_db_1 /bin/sh`                            |                                                                         Get a shell into the Postgres DB container.                                                                         |
|                   `docker exec -it kyrix_db_1 /bin/sh -c "psql postgresql://postgres:kyrixftw@localhost/postgres"`                  |                                                                           Get a shell into the Postgres instance.                                                                           |
| `docker container stop $(docker container ls -a -q) && docker system prune -a -f --volumes` |                                                                              Clear everything docker-related (you need to run it **twice** to remove all volumes, images and networks).                                                                              |