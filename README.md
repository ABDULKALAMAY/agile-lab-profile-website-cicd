# Profile website deployment

A static student profile packaged with Nginx for a Docker and Kubernetes deployment exercise.

The profile displays a name, course and university under the heading “My Profile”. The `CI/CD Pipeline Working` message is fixed page text. To verify an actual rollout, change a visible line, build a new image tag and check that the deployed page shows the change.

The repository contains the page, [Dockerfile](Dockerfile) and Kubernetes manifest. Configure any Jenkins automation separately.

## Preview locally

Open [index.html](index.html) directly or run these commands from the repository root with Docker running.

```sh
docker build -t profile-site:local .
docker run --rm -p 127.0.0.1:8080:80 profile-site:local
```

Visit [localhost on port 8080](http://127.0.0.1:8080/). Press Ctrl+C to stop the container.

## Kubernetes deployment

[deployment.yaml](deployment.yaml) defines 2 replicas and a service named `html-demo-service` on NodePort `30010`. The manifest uses the application label `html-demo`.

To use your own build, publish a tagged image to a registry accessible to your lab cluster and set `image` in the manifest to that tag. With `kubectl` pointed at the lab cluster, apply the manifest and check the service.

```sh
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get service html-demo-service
```
