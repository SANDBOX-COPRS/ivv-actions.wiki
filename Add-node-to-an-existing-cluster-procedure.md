# Add node to the cluster procedure

To add a node to your cluster, use the safescale command:
```bash
safescale cluster expand <cluster-name>
```

After creation, use the cluster-setup.yaml playbook in order to export the ssh keyfile in the infrastructure deployment directory
```bash
cd infrastructure/
ansible-playbook cluster-setup.yaml -i inventory/mycluster/hosts.ini -t hosts_update
```

Review/Edit the ansible inventory file to assign the new node to the desired role group

Deploy the security services and kubernetes playbook as explained in the infrastructure README.md