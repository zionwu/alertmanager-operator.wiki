# How to deploy
1. check out the *minikube* branch of this [repos](https://github.com/zionwu/prometheus-kubernetes).
2. run deploy.sh.
3. run `kubectl get svc -n monitoring` to find out the exposed node port for Prometheus/Alert Manager/Operator/Grafana.

# How to clean up
1. run undeploy.sh