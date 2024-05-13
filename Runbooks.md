# Runbooks

## How to Restart 
```shell
kubectl rollout restart deployment <deployment_name> -n <namespace>
```

## How to Scale Up 
```shell
kubectl scale deployment <deployment-name> --replicas=3
```

## How to Rollback
```shell
# annotate rollout
$ kubectl --context <enviroment context> annotate <deployment-name> kubernetes.io/change-cause="message"

# Show rollouts
$ kubectl rollout history <deployment-name>

# Selec which deployment to use
$ kubectl rollout undo <deployment-name> --to-revision=<VERSION NUMBER>
```
