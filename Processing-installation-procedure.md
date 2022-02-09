## Goal

This goal of this procedure is to install the processing part of the reference system platform on an **existing** reference system infrastructure. To install such infrastructure, please see follow [the infrastructure releases](https://github.com/COPRS/infrastructure/releases).

## Processing configuration

Before installing the processing part of the platform, one must configure it.

To do so:
- go to the [processing common repository](https://github.com/COPRS/production-common/tree/main)
- choose the latest release branch
- copy the folder `rs-deploy/templates` on you local machines and fill the variables needed in each file. These files are listed below.

### env/s1pro-env-init.sh

- `LOCATION`: set the variable to `/home/safescale/env`

### values.yaml

- `simulator`: for each simulator, set its variable to `true` if you want to have a simulator instead of a processor, and to `false` otherwise
- `image`: set the tag of the image to the name of the release you are using
- `mqiImage`: set the tag of the image to the name of the release you are using

### replicaCount.yaml

For each service, decide the number of replicas you wish to deploy.

### wrapper/environment-specific.sh

 - `DOCKER_REGISTRY_USER`: set the variable to your artifactory login
 - `DOCKER_REGISTRY_PASS`: set this variable to your artifactory password
 - `AUXIP_*`: set the variables your the oauth2 credentials
 - `AMALFI_DB_URL`: set the variable to `postgresql.infra.svc.cluster.local`

### wrapper/es.sh

- `ES_NAMESPACE`: set the variable to `infra`
- `ES_SVC`: set the variable to `elasticsearch-processing-es-coordinating.${ES_NAMESPACE}.svc.cluster.local`
- `ES_POD`: set the variable to `elasticsearch-processing-es-coordinating-0`
- `ES_CLUSTER_NAME`: set the variable to `elasticsearch-processing`

### wrapper/kafka.sh

- `KAFKA_NAMESPACE`: set the variable to `infra`
- `KAFKA_URL`: set the variable to `kafka-cluster-kafka-bootstrap.${KAFKA_NAMESPACE}.svc.cluster.local:9092`
- `ZOOKEEPER_LIST`: set the variable to `kafka-cluster-kafka-bootstrap.${KAFKA_NAMESPACE}.svc.cluster.local:9092`

### wrapper/mongo.sh

 - `MONGODB_USER`: set the variable to the name of the user you want to create
 - `MONGODB_PASS`: set the variable to the password you cant to create

### wrapper/s3.sh

 - `S3_ENDPOINT`: set the variable to `http://oss.eu-west-0.prod-cloud-ocb.orange-business.com`
 - `S3_REGION`: set the variable to `eu-west-0`
 - `S3_CONFIGURATION_FILE_PATH`: set the variable to `/home/safescale/.s3cfg`.
 - Uncomment the line `export S3_BUCKET_GHOST="${S3_PREFIX}-ghost";`

Once this configuration is finished, upload the modified directory to a private repository in github.

## Retrieving the processing environment scripts

 - Connect to your rs-platform and go to `/home/safescale`
 - Download the `rs_init` script: `curl -s https://raw.githubusercontent.com/COPRS/production-common/{YOUR-RELEASE-BRANCH}/rs-init/rs_init --output rs_init && chmod 770 ./rs_init`
 - Run the `rs_init` script a first time
 - Complete the setup.conf file as such:
   - `REPO_CONF`: the address to your private repository
   - `BRANCH`: the name of the release you want to use
   - `BRANCH_CONF`: the name of the branch to use on your private repository
 - Run the command `rs_init init`

**Advice**: Prepare a github token beforehand

## Processing environment initialization

 - Modify the file `env/modules/kafka.sh`: 
   - change all `--zookeeper` by `--bootstrap-server`
   - change `get statefulset kafka` line 46 by `get statefulset kafka-cluster-kafka`
   - at lines 103, 104 and, 108, add `-c ${KAFKA_CONTAINER}` after `-c ${KAFKA_POD}`
 - Modify the file `env/modules/mongo.sh`
   - comment the line: `rs_init_mongo.sh`
   - change the value of the variable `MONGO_PRIMARY` to `mongodb-0`
   - change `kubectl -n ${MONGO_NAMESPACE} exec -ti ${MONGO_PRIMARY} -- mongo` to `kubectl -n ${MONGO_NAMESPACE} exec -ti ${MONGO_PRIMARY} -c mongodb -- mongo -u root -p ${MONGODB_ROOT_PASS}`

 - Configure `s3cmd`:
   - install s3cmd: `sudo apt-get install s3cmd`
   - create the file `/home/safescale/.s3cfg` following this [documentation](https://s3tools.org/kb/item14.htm). Of all the fields, only the following are really necessary:
     - host_base
     - host_bucket
     - access_key
     - secret_key
     - use_https

Initialize the environment using the two following commands:
 - `source env/config/env/s1pro-env-init.sh`
 - `init_cluster`

## Processing bricks deployment

To deploy any of these bricks, use the command `rs_deploy install ${brick}`.

**Remark**: Make sure you sourced the `s1pro-env-init.sh` first.

### Processing-common

The first brick to deploy is the `common` brick. It holds all the ingester pods and the pods used in all processing productions such as the prip.

Requirements:
 - several infra nodes (labeled `node-role.kubernetes.io/worker=infra`)
 - one or more egresses (labeled `node-role.kubernetes.io/gateway=std`)
 - one processor "zip" with '1.1 CPU' (labeled `node-role.kubernetes.io/processor=zip`)

### Sentinel-1

The `s1` brick holds for now the aio and the asp processors, and their triggers.

Requirements:
 - several infra nodes (labeled `node-role.kubernetes.io/worker=infra`)
 - one "aio" processor with '7 CPU' (labeled `node-role.kubernetes.io/processor=aio`)
 - one "asp" processor with '7 CPU' (labeled `node-role.kubernetes.io/processor=asp`)

### Sentinel-3

The `s3` brick holds for now a L0 and an acq processors, and their triggers.

Requirements:
 - several infra nodes (labeled `node-role.kubernetes.io/worker=infra`)
 - one "l0" processor with '7 CPU' (labeled `node-role.kubernetes.io/processor=s3_l0`)
 - one "acq" processor with '7 CPU' (labeled `node-role.kubernetes.io/processor=s3_acq`)

**WARNING**: change the image to have the s3-acq-ipf processor

### Testing

The `testing` bricks holds the data simulators.

Requirements:
 - several infra nodes (labeled `node-role.kubernetes.io/worker=infra`)