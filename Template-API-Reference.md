Here we document the template APIs offered by Kyrix, which enable concise authoring of common visualizations (*__in typically a few 10s of lines of JSON__*). 

Note that SSV APIs are more complicated, and thus are documented in a [separate wiki](https://github.com/tracyhenry/Kyrix/wiki/Kyrix%E2%80%90S-API-Reference). 

# US Choropleth Maps

By passing a JSON specification of a choropleth map into [`Project.addUSMap`](https://github.com/tracyhenry/Kyrix/wiki/API-Reference#paddusmap), you can add a US choropleth map into an encompassing Kyrix application, either as a new set of canvases, or a set of new layers of existing canvases. For more details, please refer to the Kyrix API reference. We document how to specify a US choropleth map in JSON down below. An example app can be found in [this spec file](https://github.com/tracyhenry/Kyrix/blob/master/compiler/examples/USMap/USMap.js). 

* <a name="usmapdb" href="#usmapdb">**`db`**</a>: defines the database in which data (states, counties, stats) is stored. There needs to be a database table in this database for each level (state or county). See [state.table]() for more constraints on what this table should contain. 

* <a name="usmapstate" href="#usmapstate">**`state`**</a>: an object which defines the state-level choropleth map, **required**.
  * <a name="usmapstatetable" href="#usmapstatetable">**`table`**</a>: the name of the database table which stores state-level information, **required**. Specifically, this table should have 3 columns: `name` is the string name of a state (must be `name`); `rate` is the statistic variable of interest (e.g. crime rate, name can be something else, specified in [state.column](#usmapstatecolumn)) and `geomstr` is the GeoJSON string of the boundary of a state. The [data for the USMap example](https://www.dropbox.com/s/xi7bhcuxza2a0n9/usmap_new.sql) can be used to construct this table. If you load this SQL dump into Postgres, there will be a table called `state` which has the three columns needed for the [US crime rate choropleth example](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/USMap). To show some other statistics of interest, you just need to join your data with the `name` column to produce another column of stats. 

  * <a name="usmapstatecolumn" href="#usmapstatecolumn">**`column`**</a>: the column in [`state.table`](#usmapstatetable) which corresponds to the statistics of interest, **required**.

  * <a name="usmapstaterange" href="#usmapstaterange">**`range`**</a>: a 2-number array which indicates the range of the statistics of interest, **required**.