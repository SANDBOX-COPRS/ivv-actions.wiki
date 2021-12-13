# Shutdown Procedure

To shutdown your cluster, use the safescale command:
```bash
safescale cluster stop <cluster-name>
```

# Startup Procedure

To startup your cluster after a shutdown, use the safescale command:
```bash
safescale cluster start <cluster-name>
```

However, due to the shutdown procedures, the majority of pods on the Kubernetes cluster will be in state "Terminated". 

To resolve this issue: 
 - connect to the gateway of you cluster:
```bash
safescale ssh connect gw-<cluster-name>
```
- restart all statefulsets, deployments and daemonset:
```bash
for i in $(kubectl get ns | tail -n +2 | awk '{print $1}'); do kubectl rollout restart deploy -n $i; kubectl rollout restart statefulset -n $i; kubectl rollout restart daemonset -n $i; done
```
This command ensures that new pods are created to replace all the "Terminated" pods while ensuring no downtime on the user side.