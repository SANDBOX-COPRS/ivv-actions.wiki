# S2-core deployment manual

## Create the Elasticsearch indices

Retrieve the latest indices mapping from the production common repository and create the indices with the correct mapping: https://github.com/COPRS/production-common/blob/1.3.0-rc1/processing-common/doc/indices.md

You can use the code below to ease the creation. You just need to update the `indices` and `mapping` variables :
```bash
es_svc_ip=$(kubectl -n database get service/elasticsearch-processing-es-http -o jsonpath='{.spec.clusterIP}');
es_svc_port=$(kubectl -n database get service/elasticsearch-processing-es-http -o jsonpath='{.spec.ports[].port}');
indices=( mpl_orbpre mpl_orbres mpl_orbsct aux_obmemc aux_poeorb aux_preorb aux_resorb aux_cal aux_pp1 aux_pp2 aux_ins aux_wnd aux_ice aux_wav raw session aux_ece aux_scs aux_itc aux_scf aux_tec aux_tro s2_aux s3_aux );
mapping='{"mappings":{"properties":{"creationTime":{"type":"date"},"insertionTime":{"type":"date"}}}}';
for indice in ${indices[@]}; do curlcmd="curl -X PUT '${es_svc_ip}:${es_svc_port}/${indice}' -H 'Content-Type: application/json' -d '${mapping}' "; eval ${curlcmd} ; done ;
```

## Create the secrets

### Mongodb

Following the [documentation](https://github.com/COPRS/production-common/blob/1.3.0-rc1/processing-common/doc/secret.md), create the secrets for mongodb:

```bash
kubectl -n processing create secret generic mongodlq --from-literal=USERNAME=<MONGO_USER> --from-literal=PASSWORD=<MONGO_PASSWORD>
kubectl -n processing create secret generic mongoingestion --from-literal=USERNAME=<MONGO_USER> --from-literal=PASSWORD=<MONGO_PASSWORD>
kubectl -n processing create secret generic mongopreparation --from-literal=USERNAME=<MONGO_USER> --from-literal=PASSWORD=<MONGO_PASSWORD>
```

### OBS

Following the [documention](https://github.com/COPRS/production-common/blob/1.3.0-rc1/processing-common/doc/buckets.md#credentials), create the secret for the Object Storage:
```bash
kubectl -n processing create secret generic obs --from-literal=USER_ID=<ACCESS_KEY_ID> --from-literal=USER_SECRET=<SECRET_ACCESS_KEY>
```

### XBIP CGS1

Create the missing secret for the CGS1:
```bash
kubectl -n processing create secret generic xbipcgs01 --from-literal=USERNAME=<USERNAME> --from-literal=PASSWORD=<PASSWORD> 
```

### Mock

Create the missing secret for the mock (you can use the same credentials from above):
```bash
kubectl -n processing create secret generic mock --from-literal=USERNAME=<USERNAME> --from-literal=PASSWORD=<PASSWORD> 
```

## Create the mongodb user

- Connect to the mongodb with the root user:
```bash
kubectl -n database exec -ti mongodb-0 -c mongodb -- mongo -u root -p <ROOT_PASSWORD>
```

- Switch to the `coprs` database:
```bash
use coprs
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `coprs` database:
```bash
db.createUser( { user: "coprs", pwd: "coprs", roles: [ { role: "userAdmin", db: "coprs" }, { role: "readWrite", db: "coprs" } ] } )
```

- Insert a sequence for the rs-addon S1 & S3 :
```bash
db.sequence.insert({_id: "appDataJob",seq: 0})
```

- Switch to the `pw-l0u` database:
```bash
use pw-l0u
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `pw-l0u` database:
```bash
db.createUser( { user: "coprs", pwd: "coprs", roles: [ { role: "userAdmin", db: "pw-l0u" }, { role: "readWrite", db: "pw-l0u" } ] } )
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `coprs` database:
```bash
db.grantRolesToUser(
    "coprs",
    [
      { role: "userAdmin", db: "pw-l0u" },
      { role: "readWrite", db: "pw-l0u" }
    ]
)
```

- Switch to the `pw-l0c` database:
```bash
use pw-l0c
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `pw-l0c` database:
```bash
db.createUser( { user: "coprs", pwd: "coprs", roles: [ { role: "userAdmin", db: "pw-l0c" }, { role: "readWrite", db: "pw-l0c" } ] } )
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `coprs` database:
```bash
db.grantRolesToUser(
    "coprs",
    [
      { role: "userAdmin", db: "pw-l0c" },
      { role: "readWrite", db: "pw-l0c" }
    ]
)
```

- Switch to the `admin` database:
```bash
use admin
```

- Create the coprs user and grant the `userAdmin` & `readWrite` roles on the `pw-l0c` database:
```bash
db.createUser( { user: "coprs", pwd: "coprs", roles: [ { role: "userAdmin", db: "pw-l0c" }, { role: "readWrite", db: "pw-l0c" }, { role: "userAdmin", db: "pw-l0u" }, { role: "readWrite", db: "pw-l0u" }, { role: "userAdmin", db: "coprs" }, { role: "readWrite", db: "coprs" }, ] } )
```

- Grant the `root` role on the `admin` database:
```bash
db.grantRolesToUser('coprs', [{ role: 'root', db: 'admin' }])
```

## Create the Object Storage buckets

Following the [documention](https://github.com/COPRS/production-common/blob/1.3.0-rc1/processing-common/doc/buckets.md#bucket-initialization), create the buckets in the Object Storage. You can use the following commands depending of the client you use :
- `s3cmd mb s3://<BUCKET_NAME>`
- `aws s3 mb s3://<BUCKET_NAME>`

## Deploying the mocks

Following the [documentation](https://github.com/COPRS/production-common/tree/1.1.0-rc1/rs-testing), deploy an S2 mock.

- Add the rs-helm helm repo: 
```bash
helm repo add rs-helm http://artifactory.coprs.esa-copernicus.eu/artifactory/api/helm/rs-helm
```
- Install the S2 mock:
```bash
helm install rs-xbip-mock-s2 rs-helm/rs-mock-webdav --version 1.1.0 --set image.imagePullSecrets=spring-cloud-dataflow-registry-dockersecret --set mock.webdav_mission=S2 --set mock.webdav_station=SGS_ -n processing
```

- Edit the StatefulSet to change the node affinity:
```bash
kubectl -n processing edit sts rs-xbip-mock-s2
```

And Change the content starting line 41 from:
```Yaml
- matchExpressions:
  - key: node-role.kubernetes.io/worker
    operator: In
    values:
    - infra
```

to (adapt the label to your value) :
```Yaml
- matchExpressions:
  - key: node-role.kubernetes.io/core_processing
    operator: Exists
```

- And redeploy the pod to take into account the modifications:
```bash
kubectl -n processing scale sts rs-xbip-mock-s2 --replicas=0
kubectl -n processing scale sts rs-xbip-mock-s2 --replicas=1
```
- Create the file `/root/.s3cfg` file on the pod rs-xbip-mock-s2-0:
```
[default]
access_key = <ACCESS_KEY_ID>
secret_key = <SECRET_ACCESS_KEY>
check_ssl_certificate = True
guess_mime_type = True
host_base = http://oss.eu-west-0.prod-cloud-ocb.orange-business.com
host_bucket = http://oss.eu-west-0.prod-cloud-ocb.orange-business.com
use_https = True
```

## rs-core preparation

### rs-metadata-catalog-searchcontroller

- Deploy the component rs-metadata-catalog-searchcontroller:
```bash
helm install rs-metadata-catalog-searchcontroller rs-helm/rs-metadata-catalog-searchcontroller -n processing --set elasticsearch.host=elasticsearch-processing-es-coordinating.database.svc.cluster.local 
```

### core-ingestion

- Download the desired rs-core (for instance `https://artifactory.coprs.esa-copernicus.eu/artifactory/rs-docker/rs-core/RS_CORE_INGESTION_1.3.0-rc1.zip`)
- Change the following values :
  - `app.ingestion-filter.ingestion-filter.config.S*.cron-definition` to `* * * ? * * *`

- Add the nodeAffinity configuration anywhere in the file  (adapt the label to your value) :
  - `deployer.*.kubernetes.affinity.nodeAffinity={ requiredDuringSchedulingIgnoredDuringExecution: { nodeSelectorTerms: [ { matchExpressions: [ { key: 'node-role.kubernetes.io/core_processing', operator: 'Exists'}]}]}}`

-  Change the inbox and host values to match the desired values.

### core-metadata

- Download the desired rs-core (for instance `https://artifactory.coprs.esa-copernicus.eu/artifactory/rs-docker/rs-core/RS_CORE_INGESTION_1.3.0-rc1.zip`)
- Change the following values :
  - `app.metadata-extraction.elasticsearch.host` to `elasticsearch-processing-es-coordinating.database.svc.cluster.local`
  - `app.metadata-extraction.worker.product-categories.s2-aux.pattern-config` to `^(S2)(A|B|_)_(OPER|TEST)_((AUX|GIP)_[0-9A-Z_]{7})(.*)$`

- Add the nodeAffinity configuration anywhere in the file  (adapt the label to your value) :
  - `deployer.*.kubernetes.affinity.nodeAffinity={ requiredDuringSchedulingIgnoredDuringExecution: { nodeSelectorTerms: [ { matchExpressions: [ { key: 'node-role.kubernetes.io/core_processing', operator: 'Exists'}]}]}}`

- Update buckets for S2 products:
  - from `app.*.obs.bucket.s2-l0-gr=rs-s2-l0c-gr` to `app.*.obs.bucket.s2-l0-gr=rs-s2-l0c`
  - from `app.*.obs.bucket.s2-l0-ds=rs-s2-l0c-ds` to `app.*.obs.bucket.s2-l0-ds=rs-s2-l0c`
  - from `app.*.obs.bucket.s2-l0-gr-zip=rs-s2-l0c-gr-zip` to `app.*.obs.bucket.s2-l0-gr-zip=rs-s2-l0c-zip`
  - from `app.*.obs.bucket.s2-l0-ds-zip=rs-s2-l0c-ds-zip` to `app.*.obs.bucket.s2-l0-ds-zip=rs-s2-l0c-zip`

### core-auxip

- Copy the configuration used for core-ingestion
- In the `stream-application-list.properties`, add the line:
```
processor.ingestion-uncompress=docker:artifactory.coprs.esa-copernicus.eu/werum-docker/rs-core-compression-worker:1.1.1-rc1
```
- In the file `stream-definition.properties`, change the stream definition to:
```
ingestion-trigger | ingestion-filter | ingestion-worker | ingestion-uncompress > :catalog-job
```
- Change the inbox parameters to match the S2_AUX_ZIP parameters and regex
- Add the compression-worker applications parameters:
- Add the compression-worker deployer properties

## Deploying the rs-core

Once the rs-core are configured, zip the configuration and use the [infrastructure](https://github.com/COPRS/infrastructure/tree/release/0.7.0) playbook to deploy the streams :
```bash
ansible-playbook deploy-rs-addon.yaml \     
    -i inventory/sample/hosts.yaml -e rs_addon_location=<path-to-rs-core-ingestion-zip> \
  -e stream_name=ingestion
```
```bash
ansible-playbook deploy-rs-addon.yaml \     
    -i inventory/sample/hosts.yaml -e rs_addon_location=<path-to-rs-core-auxip-zip> \
  -e stream_name=auxip
```
```bash
ansible-playbook deploy-rs-addon.yaml \     
    -i inventory/sample/hosts.yaml -e rs_addon_location=<path-to-rs-core-metadata-zip> \
  -e stream_name=metadata
```

## Ingest data through the mock

- Connect to the s2 mock: `kubectl exec -it -n processing rs-xbip-mock-s2-0 -c rs-xbip-mock-s2-webdav -- bash`
- Add your s3cfg config in `/root/.s3cfg`

### Sessions

- Go to `/var/lib/dav/data/NOMINAL/SGS_`
- Copy the session files from the bucket to the appropriate folder: `s3cmd get -r <my-s3-bucket-folder> S2(A|B)/<my-folder>`

### AUXs

- Go to `/var/lib/dav/data/NOMINAL/AUX`
- Copy the AUX files from the bucket to the current folder: `s3cmd get -r <my-s3-bucket-folder> .`

## RS-addons deployment

### L0U

#### Update the properties files

- In the `stream-definition.properties`:
  - Change the output of the definition from `:catalog-jobs` to `:catalog-job`
  - Add a space in between the `:` and the name of the ressource, from `filter-input-l0u:filter` to `filter-input-l0u: filter`
  - Add a space in between the `:` and the name of the ressource, from `router-output-l0u:router` to `router-output-l0u: router`
- In the `stream-parameters.properties`:
  - Add the line: `deployer.*.kubernetes.affinity.nodeAffinity={ requiredDuringSchedulingIgnoredDuringExecution: { nodeSelectorTerms: [ { matchExpressions: [ { key: 'node-role.kubernetes.io/processing', operator: 'Exists'}]}]}}`
  - Update the values of `deployer.ew-l0u.kubernetes.liveness-probe-period` and `deployer.ew-l0u.kubernetes.liveness-probe-timeout` to 60
  - Update the value of `app.pw-l0u.mongo.authenticationDatabase` to coprs
- In the file `additionnal_resources/Secret.yaml`, update the values' part like so:
```YAML
[...]
data:
  obs.accessKey: "{{ s2.s3.access_key }}"
  obs.secretKey: "{{ s2.s3.secret_key }}"
[...]
data:
  mongo.password: "{{ s2.mongodb.password }}"
  mongo.username: "{{ s2.mongodb.username }}"
  obs.accessKey: "{{ s2.s3.access_key }}"
  obs.secretKey: "{{ s2.s3.secret_key }}"
[...]
```

#### Create the new zip file

`zip -r RS_ADDON_S2_L0U_0.9.0-RC1.zip RS_ADDON_S2_L0U_0.9.0-RC1_Release_Note.pdf RS_ADDON_S2_L0U_0.9.0-RC1_Manifest.json RS_ADDON_S2_L0U_0.9.0-RC1_Executables`

#### Deploy the stream
`ansible-playbook deploy-rs-addon.yaml -i inventory/mycluster/hosts.yaml -e rs_addon_location=<PATH_OF_THE_ZIP>/RS_ADDON_S2_L0U_0.9.0-RC1.zip -e stream_name=s2-l0u`

### L0C

#### Update the properties files
- In the `stream-definition.properties`, change the output of the definition:
  - From `:catalog-jobs` to `:catalog-job`
- In the `stream-parameters.properties`:
  - Add the line `deployer.*.kubernetes.affinity.nodeAffinity={ requiredDuringSchedulingIgnoredDuringExecution: { nodeSelectorTerms: [ { matchExpressions: [ { key: 'node-role.kubernetes.io/processing', operator: 'Exists'}]}]}}`
  - Update the values of `deployer.ew-l0c.kubernetes.liveness-probe-period` and `deployer.ew-l0c.kubernetes.liveness-probe-timeout` to 60
  - Update the value of `app.pw-l0c.mongo.authenticationDatabase` to coprs
- In additional_resources (only for IVV/DEV environment):
  - Create a file `PVC.yaml`:
    ```YAML
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: s2-dem
      namespace: processing
    spec:
      accessModes:
        - ReadWriteMany
      resources:
        requests:
          storage: 2Gi
      storageClassName: ceph-fs
    ```
  - Update the values' part of the secret's yaml like so:
```YAML
[...]
data:
  obs.accessKey: "{{ s2.s3.access_key }}"
  obs.secretKey: "{{ s2.s3.secret_key }}"
[...]
data:
  mongo.password: "{{ s2.mongodb.password }}"
  mongo.username: "{{ s2.mongodb.username }}"
  obs.accessKey: "{{ s2.s3.access_key }}"
  obs.secretKey: "{{ s2.s3.secret_key }}"
[...]
```

#### Create the new zip file

`zip -r RS_ADDON_S2_L0C_0.9.0-RC1.zip RS_ADDON_S2_L0C_0.9.0-RC1_Release_Note.pdf RS_ADDON_S2_L0C_0.9.0-RC1_Manifest.json RS_ADDON_S2_L0C_0.9.0-RC1_Executables`

#### Deploy the stream
`ansible-playbook deploy-rs-addon.yaml -i inventory/mycluster/hosts.yaml -e rs_addon_location=<PATH_OF_THE_ZIP>/RS_ADDON_S2_L0C_0.9.0-RC1.zip -e stream_name=s2-l0c`

## Copy the DEM_GLOBEF on the /dem partition using the execution worker:

- Download locally the **DEM_GLOBEF** from s3://testdata-rs-ivv/dem/S2/S2__OPER_DEM_GLOBEF_PDMC_20091210T235100_S20091210T235134.DBL
- Copy the folder `S2__OPER_DEM_GLOBEF_PDMC_20091210T235100_S20091210T235134.DBL` on the `/dem` partition of the PVC `processing/dem` using kubectl cp and the execution worker pod (the preparation worker loops in error if this file is not present)
