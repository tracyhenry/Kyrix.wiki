At this time, only the "dots" synthetic dataset supports parallel indexing "out of the box," ([dots-uniform-pushdown](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/dots-pushdown-uniform)) though you can adapt it to other data sets. There are two issues: (1) the "getBBoxCoordinates" is hardcoded - see bboxfunc in [PsqlNativeBoxIndexer.java](https://github.com/tracyhenry/Kyrix/tree/master/back-end/src/main/java/index/PsqlNativeBoxIndexer.java). (2) the [reload-dots-pushdown-uniform.sh](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/dots-pushdown-uniform/reload-dots-pushdown-uniform.sh) script needs to be adapted for your dataset. (3) though it's not directly related to parallelism, the transform.js function must be carefully coded to avoid bottlenecking on JavaScript - see [transforms.js](https://github.com/tracyhenry/Kyrix/tree/master/compiler/examples/dots-pushdown-uniform/transforms.js) for an example.

Kyrix serving is not parallelized at this time, and indeed the system overhead of coordinating queries can lead to substantial latency (800-2000msec in our tests). It's current work and open research on how to improve this - we believe there are ways to reduce the fixed overhead per-query for pan/zoom operations, such as sharding by canvas location (x/y) and then "skipping" the coordinator node and querying the shards directly from the Kyrix server.

Parallel Kyrix is implemented using [Kubernetes on Google Cloud](https://cloud.google.com/kubernetes-engine/) for orchestration and the [Citus Postgres extension](https://citusdata.com) to provide parallel query/update/DDL. It would be straightforward to port this to other Kubernetes providers. To execute the JavaScript transform function inside Postgres (and avoid bottlenecking on the Kyrix middleware), we use [plv8](https://www.google.com/search?q=plv8), though you could (in theory) run multiple Kyrix middleware servers.

To use parallel Kyrix, you will need a Kubernetes cluster provider - these instructions are for Google Cloud and assume your client is running on Ubuntu 18.04.

1. install kubectl  (e.g. `sudo snap install kubectl --classic` - [kubectl docs](https://kubernetes.io/docs/tasks/tools/install-kubectl/))
2. setup kubectl to the given cluster (e.g. `gcloud container clusters get-credentials <cluster name>` - [gcloud install instructions](https://cloud.google.com/sdk/docs/downloads-apt-get))
3. run `cd cluster-scripts; ./redeploy-citus; ./redeploy-kyrix-server` then wait for "Backend server started..." (see above)
4. look for "Kyrix running; run 'source cluster-scripts/setup-kyrix-vars.env' for convenience scripts/functions or visit http://<ipaddr>:8000/
5. point a browser at this URL - for most kubernetes providers, no firewall changes should be required.
6. to load the larger 'dots' dataset, run a command like this: `cd cluster-scripts; SCALE=1 KYRIX_DB_RELOAD_FORCE=1  DATA=dots-pushdown-uniform ./restart-kyrix-server.sh`
(SCALE multiplies the dataset by this amount - start with SCALE=1, then try SCALE=10 etc)
7. reload your browser, you should see dots.  If you don't, it could be that the density is too low - either increase SCALE or modify dots.js to reduce the canvas size.

note: the Kyrix indexing pipeline automatically detects the number of machine instances and cores per machine, and sets the number of Citus "shards" (Postgres tables) to one per core, i.e. if you use 96-core machines, then you will find 96 PostgreSQL tables on each machine in the one database.
