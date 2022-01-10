# Add node to the cluster procedure

To add a node to your cluster, use the safescale command:
```bash
safescale cluster expand <cluster-name>
```

After creation, export the ssh keyfile in the infrasture deployment directory
```bash
cd infrastructure/.ssh/
safescale ssh run -c 'cat ~/.ssh/id_rsa' <new-node-name> > .ssh/<new-node-name>.pem
chmod 0600 .ssh/<new-node-name>
```

Get new node private ip address
```bash
safescale cluster inspect cluster-ivv|jq|grep -C 1 <new-node>
```

Edit the ansible inventory file so to add the new node:
 - In the group [all]:  with the according information (ip address, path to ssh keyfile).
 - And in the desired role group

Deploy the security services and kubernetes playbook as explained in the infrastructure README.md