# Profile website deployment

A static student profile packaged with Nginx for a Docker and Kubernetes deployment exercise.

The profile displays a name, course and university under the heading “My Profile”. The `CI/CD Pipeline Working` message is fixed page text. To verify an actual rollout, change a visible line, build a new image tag and check that the deployed page shows the change.

The repository contains the page, [Dockerfile](Dockerfile) and Kubernetes manifest. Configure any Jenkins automation separately.

## Preview locally

Open [index.html](index.html) directly or run these commands from the repository root with Docker running in Linux container mode. If the host port is busy, change the number before `:80` and use the new port in your browser.

```sh
docker build -t profile-site:local .
docker run --rm -p 127.0.0.1:40010:80 profile-site:local
```

Visit [localhost on port 40010](http://127.0.0.1:40010/). Press Ctrl+C to stop the container.

## Run on Kubernetes

Use a fresh lab namespace in your chosen cluster with a recent `kubectl`. Run these commands from the project root. Use the same namespace for all commands. The cluster needs access to the public `nginx:1.28-alpine` image. Kustomize packages the local HTML in a ConfigMap, so the preview needs no personal Docker Hub account.

```sh
kubectl config current-context
kubectl apply -k .
kubectl rollout status deployment/html-demo --timeout=180s
kubectl port-forward service/html-demo-service 41010:80
```

Open [the Kubernetes preview](http://127.0.0.1:41010/) while port forwarding runs. If the port is busy, change the number before `:80`. The service is internal to the cluster. Use a separate namespace from any previous NodePort deployment. Stop forwarding with Ctrl+C.

[deployment.yaml](deployment.yaml) is a standalone snapshot for `kubectl apply -f deployment.yaml`. After editing the page, use `kubectl apply -k .` to load the latest files. The [base resources](k8s/resources.yaml) and [mount patch](k8s/site.yaml) work together. Use the complete configuration above.
