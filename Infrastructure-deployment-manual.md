# Infrastructure deployment - IVV Notes

## Applicability

Instructions have been used successfully for the following setup:

- [COPRS Infrastructure release 0.3.0](https://github.com/COPRS/infrastructure/tree/release/0.3.0)
- Deployment on FlexibleEngine Cloud provider


## This document

This aims to provide complementary information about configuration and time estimation to the [README](https://github.com/COPRS/infrastructure/blob/release/0.3.0/README.md) and [how-to]() delivered by the development team.

Following topics are covered:
  * Requirements - Both Integrators system and cloud provider target
  * [Quickstart walkthrough](https://github.com/SANDBOX-COPRS/ivv-actions/wiki/_new#quickstart-walkthrough) - [README.md](https://github.com/COPRS/infrastructure/blob/release/0.3.0/README.md) with comments and time estimation
  * [Extra configuration](https://github.com/SANDBOX-COPRS/ivv-actions/wiki/_new#extra-configuration) - Manual steps with some details


## Integrator's system requirements (machine named as Bastion in project README)

  * Assumes running Linux distribution with these basics packages installed :
    *  python3
    *  python3-pip
    *  git

  * Safescale : >= v21.11.0 (https://github.com/CS-SI/SafeScale)
  * openstacksdk : >= v0.12.0 (https://pypi.org/project/openstacksdk/)
  * qemu-system : >= v4.2.1 (https://packages.ubuntu.com/focal/qemu-kvm / https://packages.ubuntu.com/focal/qemu-system-x86)
  * Packer : >= v1.7.8 (https://github.com/hashicorp/packer)

For information, IVV uses Ubuntu 20.04.

Before deploying, one needs to be sure to have configured a safescale tenant file, see [safescale documentation project](https://github.com/CS-SI/SafeScale/tree/master/doc) for help.


## General System requirements used during the deployment

In order to complete the deployment, one needs to have enough privileges in order to create/configure the following:

  * LoadBalancer, this feature is needed in order to expose the platform services publicly. 
  * Domain Name,  with API secrets with enough privileges on the zone in order to configure CertManager (Used for certificates creation and renewal) 
  * S3 buckets,  with Cloud Provider API secrets with enough privileges to read/write in the created buckets. (Used for backups, metrics data)

Examples of these configurations are detailed in [Extra configuration](https://github.com/SANDBOX-COPRS/ivv-actions/wiki/_new#extra-configuration) of this document.

## Quickstart walkthrough

This part aims to show the key steps of the [README documentation](https://github.com/COPRS/infrastructure/blob/release/0.3.0/README.md) with time estimation.
Time estimation is based on IVV setup which aims to be close to the expected OPS one.
Total time estimation for the deployment is around 3 hours

Notice : Every block after 'From readme:' is comming from the development README guide release 0.3.0. 

As some step of the deployment are taking computation time without interaction, some configuration can be prepared in parallel, which is indicated in this walkthrough.


  * Retrieve and use the correct release (Time estimation: -1min)

    From readme:
    ```bash 
    git clone https://github.com/COPRS/infrastructure.git
    cd infrastructure
    git checkout release/0.3.0
     ```

  * Download kubespray and dependencies (Time estimation: 3min)

    From readme:
    ```bash 
    git submodule update --init
    python3 -m pip install --user -r collections/kubespray/requirements.txt
    ansible-galaxy collection install \
        kubernetes.core \
        openstack.cloud
     ```
    
  * Initialize and review/configure the inventory to fit your needs (Time estimation: 5min)

    Notice, in the cluster.yaml var file, you can specify the cluster complexity (which is a Safescale parameter related to the cluster sizing, see the [safescale project documentation](https://github.com/CS-SI/SafeScale/tree/master/doc) for more information). For IVV team, we use a Large complexity.

    Furthermore, this file (cluster.yaml) is used to indicate the cluster sizing with number of nodes, resources.

    From readme:
    ```bash 
    # Copy ``inventory/sample`` as ``inventory/mycluster``
    cp -rfp inventory/sample inventory/mycluster
    
    # Review and change paramters under ``inventory/mycluster/group_vars`` or ``inventory/mycluster/host_vars``
    cat inventory/mycluster/host_vars/localhost/cluster.yaml
    cat inventory/mycluster/host_vars/localhost/image.yaml
    cat inventory/mycluster/group_vars/all/kubespray.yaml
    cat inventory/mycluster/group_vars/bastion/apps.yaml
    ```

  * Generate and upload on cloud provider the os image (Ubuntu 20.04) for the future nodes - Only played when the image needs a refresh or not present on the cloud provider (Time estimation: 20min)  

    As this step takes ~20 minutes to complete, one can start to take a look at the apps configurations.

    From readme:
    ```bash 
    # If needed create an image for the machines with Packer
    ansible-playbook image.yaml \
        -i inventory/mycluster/hosts.ini
    ```

  * Instructs safescale to create the cluster with the previously configured values, depending on your needs, this might take a while (Time estimation: 60min for a Large complexity)  

    Notice: Prior initiating this playbook execution, one has to make sure that safescale daemon (safescaled) is running as the instructions from the playbook are using the safescale command.
    We recommend to launch safescaled with the debug and verbose flags so to have an idea on how things are going.
    ```bash
        safescaled -d -v
    ``` 

    As this step takes ~60 minutes to complete, one can start to take a look at the apps configurations.

    From readme:
    ```bash 
    # Deploy machines with safescale
    ansible-playbook cluster-setup.yaml \
        -i inventory/mycluster/hosts.ini
    ``` 

  * Expand manually the cluster [Optional] (Time estimation: 15 per added node)  
    This step is optional. Adding node at this stage is time efficient because security services, Kubernetes are still to be deployed.
    Depending on the desired infrastructure, changes (filter pattern) on the safescale tenant file has to be made (safescale daemon has to be restarted after changes).
    Expanding the cluster can be achieved with the command 

    ```bash
    safescale cluster expand CLUSTER_NAME
    ```

    After expansion, one has to update the ansible inventory. This can be achieved with the cluster-setup.yaml playbook with the tag hosts_update.
    More information about adding node can be found on the COPRS/infrastructure project how-to.


  * Deploy and configure security components on nodes (Time estimation: 10min )  
    
    Depending on your requirements, some configuration may be done before deploying these services.
    See [development security how-to](https://github.com/COPRS/infrastructure/blob/release/0.3.0/doc/how-to/Security%20Cots.md) for guidance.

    From readme:
    ```bash 
    # Install security services
    ansible-playbook security.yaml \
        -i inventory/mycluster/hosts.ini \
        --become
    ``` 
    
  * Deploy Kubernetes (Time estimation: 30min )  
    From readme:
    ```bash 
    # Deploy kubernetes with Kubespray - run the playbook as root
    # The option `--become` is required, for example writing SSL keys in /etc/,
    # installing packages and interacting with various systemd daemons.
    # Without --become the playbook will fail to run!
    ansible-playbook collections/kubespray/cluster.yml \
        -i inventory/mycluster/hosts.ini \
        --become
    
    # Enable pod security policies on the cluster
    # /!\ you first need to create the psp and crb resources
    # before enabling the admission plugin
    ansible-playbook collections/kubespray/upgrade-cluster.yml \
        -i inventory/mycluster/hosts.ini \
        --tags cluster-roles \
        -e podsecuritypolicy_enabled=true \
        --become
    
    ansible-playbook collections/kubespray/upgrade-cluster.yml \
        -i inventory/mycluster/hosts.ini \
        --tags master \
        -e podsecuritypolicy_enabled=true \
        --become
    ``` 
    
  * Finalize RS general configuration (Time estimation: 5min )  
    This step finalizes the infrastructure configuration (ldap connection, egress with generated EIPs, gateway environment...).

    From readme:
    ```bash 
    # Prepare the cluster for Reference System
    ansible-playbook rs-setup.yaml \
        -i inventory/mycluster/hosts.ini
    ``` 
 

  * Configure applications - See [Extra configuration](https://github.com/SANDBOX-COPRS/ivv-actions/wiki/_new#extra-configuration) part of this document for help. (Time estimation: N/A)

    The following configuration has to be done before next step:

    * Helm/Kustomize values
    * Replace placeholder values DOMAIN,APIKEY,S3 Buckets
    * Generate Linkerd certificates
    * Request Stash license

    For 'Helm/Kustomize values' part, each application in the apps folder has to be reviewed/changed in order to meet your needs. This is done through Helm values / kustomize files.
    These configuration files should'nt be shared publicly.
    

  * Deploy applications (Time estimation: 15min )  
    From readme:
    ```bash 
    # deploy apps
    ansible-playbook apps.yaml \
        -i inventory/mycluster/hosts.ini
    ``` 


  * Deploy Graylog content pack [Optional] (Time estimation: 5min )  
    From readme:
    ```bash 
    # Install graylog content packs (Optionnal)
    ansible-playbook configure-graylog.yaml \
    -i inventory/mycluster/hosts.ini
    ``` 


  * Assign custom EIP to egress [Optional] (Time estimation: 5min )  
    Through the provider console, proceed to bind the desired external IPs to the egress nodes.

    NOTE: Beware if the cluster has to be deleted, unbind these IPs before deletion.
    When safescale is triggered to delete the infrastructure it also delete the IPs.


## Extra configuration

This part aims to provide more in depth information about component configuration

### Apps - Configure apps to use your domain name
Has to be done before:
  * apps deployment (playbook apps.yaml)

Replace all occurences of DOMAIN_NAME in the repo by your own domain name.
This can be done manually while configurind applications or with the following command:

From the infrastructure folder:
```bash
find ./apps -type f -print0|xargs -0 sed -i 's/DOMAIN_NAME/mydomain.com/g'
```

### Apps - Configure apps to use your cloud provider resources (buckets, keys)

Has to be done before:
  * apps deployment (playbook apps.yaml)


Following placeholders values have to be replaced:

S3 Buckets:
  * Authentication in order to access provider buckets
    * S3_ACCESS_KEY
    * S3_SECRET_KEY
    * S3_ENDPOINT
    * S3_REGION
  
  * Buckets names used by the applications. For the current release (0.3.0), these have be created manually.
    * S3_LDAP_BACKUP_BUCKET
    * ES_SECU_BUCKET
    * ES_PRO_BUCKET
    * S3_POSTGRESQL_BACKUP_BUCKET
    * S3_ELASTICSEARCH_BACKUP_BUCKET


### Linkerd - Certificate generation

Has to be done after:
  * rs preparation (playbook rs-setup.yaml)

Has to be done before:
  * apps deployment (playbook apps.yaml)


With the help of this documentation [Linkerd.io - generate-certificates ](https://linkerd.io/2.10/tasks/generate-certificates/)
Generate a trust anchor and issuer certificate, copy these in the  apps/10-linkerd2/values.yaml file (starting at line 201)



### Stash - Request and add license

Has to be done after:
  * rs preparation (playbook rs-setup.yaml)

Has to be done before:
  * apps deployment (playbook apps.yaml)

Note: 
  * license is bound to a cluster ID. In a situation where one is initializing a new cluster, a new registration is required.
  * IVV uses community license that is valid for 1 year

  - Get cluster id (required by stash) : 
     ```bash
     #Execute this command on your platform
     kubectl get ns kube-system -o=jsonpath='{.metadata.uid}'
     #Copy the returned value (cluster id)
     ```
  - Request a license on : [stash license](https://license-issuer.appscode.com/?p=stash-community), use a valid information, license is sent through email.
  - Copy the license from the received email
  - In the stash configuration directory, copy the bloc certificate  in the values.yaml file at the key 'license'
 

### CertManager - Configuration

Has to be done after:
  * apps deployment (playbook apps.yaml)

Requires:
  * Service account on your domain name provider which allows modification on the domain zone

Note about the ACME challenge used : 
    HTTP-01 challenge can't be used (temporarily) because of an issue on the apisix ingress controller.
    DNS-01 is used instead, documentation and domain name provider compatibility can be found on the [cert manager documentation about DNS-01](https://cert-manager.io/docs/configuration/acme/dns01/)

This configuration may vary as it depends on your domain name and certificate provider. 

The general idea is to create 3 resources (in the infra namespace)
  * Secret - Contains service account from your domain name provider 
  * Issuer - Contains information about certificate issuer and challenge used.
  * Certificates - Contains ref to the issuer and list of domain names for certificate request (can be wildcard)
