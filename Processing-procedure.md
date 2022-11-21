## Goal

This goal of this procedure is to process a session using the mock pods.

A list of useful commands is available at the end of this page.

## Auxiliary files

When ingested during the normal operations, files are ingested through the combination of the `s1pro-ingestion_auxip_trigger`/`ingestion_auxip_worker` pods.

When testing for specific sessions, the files must be ingested in the `s1pro-contingency-ingestion` pod.

To ingest new auxiliary files:
 - copy them from the ivv bucket to a local directory: 
   - `s3cmd get -r s3://testdata-rs-ivv/auxiliary-files/<auxiliary-files-directory> .`
 - copy the directory to the ingestion pod: 
   - `kubectl -n processing cp /<auxiliary-files-directory> s1pro-contingency-ingestion-0:/data/inbox/ -c ingestion-trigger`
 - connect to the ingestion pod: 
   - `kubectl -n processing exec -ti s1pro-contingency-ingestion-0 -c ingestion-trigger -- bash`
 - copy the files in the `/data/inbox/AUX` directory: 
   - `mv /data/inbox/<auxiliary-files-directory>/* /data/inbox/AUX/`

You can then check the logs of the ingestion worker container in the pod to check the files are ingested: `kubectl logs -n processing s1pro-contingency-ingestion-0 ingestion-worker | less`

You can also check the elasticsearch indexes to see whether they are in the metadatacatalog (cf [the bottom section](#useful-commands)).

## XBIP sessions

In the session data available to the IVV teams, the only xbip session files come from the SGS station. The files associated with the SGS station are to be put in the cgs02 mock.

To ingest these files:
- use the command `cat .s3cfg` to get the s3cmd configuration on the current cluster
- connect to the mock pod: 
  - `kubectl exec -it -n processing s1pro-mock-webdav-cgs02-0 -c s1pro-mock-webdav-cgs02-webdav -- bash`
- copy the `.s3cfg` configuration in `/root/.s3cfg`
- go to the directory `/var/lib/dav/data/NOMINAL/SGS_/`
- using the command `s3cmd ls s3://testdata-rs-ivv/sessions/` choose the session you wish to ingest
- according to whether the session is S1A or S1B, go to the folder, and create a directory with the same name as the session you wish to ingest
- copy the file from the ivv bucket to the mock pod:
  - `s3cmd get -r s3://testdata-rs-ivv/sessions/S1AXXX S1AXXX`


You can check the logs of the `s1pro-ingestion-xbip-cgs02-trigger-0` pod to see whether the files have been detected.

## EDIP sessions

**Disclaimer**: at the time of writing of this document only the session ingestion with the edip-pedc mock have been done.

The steps to ingest an edip sessions are similar to the ones for an xbip session.
- use the command `cat .s3cfg` to get the s3cmd configuration on the current cluster
- connect to the mock pod:
  - `kubectl exec -it -n processing s1pro-mock-edip-pedc-0 -c s1pro-mock-edip-pedc -- bash`
- copy the `.s3cfg` configuration in `/root/.s3cfg`
- go the directory `/data/NOMINAL`
- create a directory `S1A`
- according to the session you wish to ingest ("L2019*"), create a directory in S1A with the name 
- copy the file from the ivv bucket to the mock pod:
  - `s3cmd get -r --no-ssl s3://testdata-rs-ivv/sessions/L2019XXX S1A/L2019XXX`

You can check the logs of the `s1pro-ingestion-edip-pedc-trigger-0` pod to see whether the files have been detected.

## S3 sessions
The steps to ingest an edip sessions are similar to the ones for an xbip session.
- use the command `cat .s3cfg` to get the s3cmd configuration on the current cluster
- connect to the mock pod:
  - `kubectl exec -it -n processing s1pro-mock-webdav-s3-0 -c s1pro-mock-webdav-s3-webdav -- bash`
- copy the `.s3cfg` configuration in `/root/.s3cfg`
- go the directory `/var/lib/dav/data/NOMINAL/S3__/`
- according to the session you wish to ingest ("S3A/S3B"), create a directory in "`001/S3X_XXX`" in the appropriate directory. 
- copy the file from the ivv bucket to the mock pod:
  - `s3cmd get -r --no-ssl s3://testdata-rs-ivv/sessions/S3X_XXX S3X/001/S3X_XXX`

You can check the logs of the `s1pro-ingestion-xbip-s3-trigger-0` pod to see whether the files have been detected.

## Processing chains

The processing chains go as follows:
* **EDIP**: 
  * EDIP-trigger
  * EDIP-worker
  * metadata-catalog
  * s1pro-aio-preparation-worker  
  * s1pro-aio-execution-worker
  * metadata-catalog
  * s1pro-asp preparation worker 
  * s1pro-asp-execution-worker 
  * metadata-catalog
* **XBIP**: 
  * XBIP-trigger
  * XBIP-worker
  * metadata-catalog
  * s1pro-aio-preparation-worker
  * s1pro-aio-execution-worker
  * metadata-catalog
  * s1pro-asp preparation-worker
  * s1pro-asp-execution-worker
  * metadata-catalog
* **S3**: 
  * XBIP-trigger
  * XBIP-worker
  * metadata-catalog
  * s1pro-acq-prepration-worker
  * s1pro-acq-execution-worker
  * metadata-catalog
  * s1pro-s3-l0-preparation-worker
  * s1pro-s3-l0-execution-worker
  * metadata-catalog

If an issue arises at one point of the chain, don't hesitate to check out the previous one.


## Delete an already ingested session

Ingested sessions are present:
- in elasticsearch
- in the buckets
- in mongodb

To delete EDIP and XBIP sessions:
 - elasticsearch:
   - delete all related entries in the following indexes:
     - l0_slice
     - raw
     - l0_segment
     - session
 - buckets:
**Disclaimer**: Some buckets are shared with the CSFRANCE dev team (ie rs-session-files), before deletion see with the DEV team.
                Never delete content under rs-s2-dem and rs-s2-grid.
   - delete all related entries in the buckets:
     - rs-l0-segments
     - rs-l0-segments-zip
     - rs-l0-slices
     - rs-l0-slices-zip
     - rs-l0-acns
     - rs-session-files
 - mongodb:
   - delete all entries in `inboxEntries` with a name such as `*S1*`

To delete S3 sessions:
 - elasticsearch:
   - delete all related entries in the following indexes:
     - raw
     - s3_l0
     - s3_granules
     - session
 - buckets
   - delete all related entries in the buckets:
     - rs-granules
     - rs-granules-zip 
     - rs-l0
     - rs-l0-zip
  
- mongodb:
   - delete all entries in `inboxEntries` with a name such as `*S3*`

## Useful commands

### Elasticsearch

#### Consult data
- check all indices:
  - `curl -XGET http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/_cat/indices`
- check the values of a particular index:
  - `curl -XGET http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/<specific_index>/_search?pretty -H 'Content-type: application/json'`
- make a query:
  - `curl -XGET http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/<index>/_search?pretty -H 'Content-type: application/json' -d '{"query":{"match":{"variable":"value1"}}}'` 
- make a wildcard query:
  - `curl -XGET http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/<index>/_search?pretty -H 'Content-type: application/json' -d '{"query":{"wildcard":{"variable":"val*"}}}'` 

NB: to delete all values in an index, use the matchall query: `'{"query":{"match_all":{}}}'`

#### Delete data
- delete a specific value:
  - `curl -XDELETE http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/<index>/_doc/<index_of_the_data>`
- delete by query
  - `curl -XPOST http://elasticsearch-processing-es-coordinating.infra.svc.cluster.local:9200/<index>/_delete_by_query -H 'Content-type: application/json' -d '{"query":{"match":{"variable":"value1"}}}'`

**NB**: Deletion by query doesn't work with wildcards

### s3cmd

- list a directory
  - `s3cmd ls <directory>`
- copy a file to a local path
  - `s3cmd get <file> <local path>`
- copy a directory to a local path
  - `s3cmd get -r <directory> <local path>`
- delete a file
  - `s3cmd del <file>`
- delete a directory
  - `s3cmd del -r <directory>`
- delete a bucket
  - `s3cmd del -r --force <bucket>`
- create a bucket
  - `s3cmd mb <bucket>`
  
**NB**: all files and directories in the bucket must be written with their full path (ex: "s3://my-bucket/my-directory/my-file)

### mongodb

The sourcing of the file `env/config/env/s1pro-env-init.sh` allows you to have the mongodb password in an environment variable.

This way, you can connect to mongodb using the command:
`kubectl exec -it -n infra mongodb-0 -c mongodb -- mongo -u root -p $MONGODB_ROOT_PASS`

All the processing data are in the `coprs` database, so the first command must **always** be: `use coprs`
- delete a value:
  - `db.mycollection.deleteOne({"id":"my-value"})`
- delete many values using a regex:
  - `db.mycollection.deleteMany({"name":{$regex: "my-value*"}})` 

### Troubleshooting

Sometimes, session files don't go the worker pod. Go to `env/helm/processing-common/<name-of-the-filter>/config/app/application.yml` to check whether the associated filter has been disabled.
