# Kubernetes

https://kind.sigs.k8s.io/

- Use "RED" metrics
  - err rate: code!=2xx -- express as percent of total rate
  - req rate: code==2xx -- display by endpoint, aggregate, and per pod
  - req latency: code==2xx -- ... (requires histogram w/ bucketing)
- Prometheus:
  - err rate
    `sum (rate(http_request_duration_seconds_count{job="shortd",code!~"^2.*"}[10s]))`
    ` / sum (rate(http_request_duration_seconds_count{job="shortd"}[10s]))`
    - not sure if by handler works with `/` because my handler always succeed
      or fail
    `sum by(handler)(rate(http_request_duration_seconds_count{job="shortd",code!~"^2.*"}[10s]))`
    ` / sum by(handler) (rate(http_request_duration_seconds_count{job="shortd"}[10s]))`
  - req rate
    `sum by(handler)(rate(http_request_duration_seconds_count{job="shortd",code=~"^2.*"}[10s]))`
    - use 1m more reasonable in production
  - duration (...) -- uses histogram of durations
  - build queries for the above, examples all described at:
    - see: https://alex.dzyoba.com/blog/go-prometheus-service/
- Grafana:
  - how to run the prometheus docker image:
    - https://medium.com/@gsisimogang/instrumenting-golang-server-in-5-min-c1c32489add3
    - instrumentation example is a bit crap

-- consistently report rate as ops/min? ops/hour?

- good article:
  - https://povilasv.me/prometheus-go-metrics/
    - describes a bit what the metrics mean, and how collected
  - https://alex.dzyoba.com/blog/go-prometheus-service/
    - google SRE: linked to above, read it
    - red method: ditto
    - 4 golden signals:
      1. Traffic or Request Rate
      2. Errors
      3. Latency or Duration of the requests
      4. Saturation
  - https://www.weave.works/blog/of-metrics-and-middleware/
  - https://prometheus.io/docs/practices/histograms/#quantiles
  - top-level route name... add as label:
    https://github.com/weaveworks/common/blob/master/middleware/instrument.go#L43
    don't want every one, just the top-level
  - https://github.com/go-swagger/go-swagger/issues/1120#issuecomment-419577629
>  One of the other drawbacks of Summaries is that they cannot be combined
>  together, because quantiles cannot be averaged. Therefore, Summaries should
>  only be used for metrics that make sense at an individual instance level
>  (e.g. garbage collection times) or if the service in question is only going
>  to have a single instance.
- https://blog.pvincent.io/2017/12/prometheus-blog-series-part-2-metric-types/


  Our recommended onboarding path for Kubernetes is still minikube, kubectl run,
  and then maybe start playing with the Prometheus Operator to monitor the app
  you deployed with kubectl run.

## (Un)Graceful Shutdown

- https://philpearl.github.io/post/k8s_ingress/

## Operators

* Operator pattern:
  https://kubernetes.io/docs/concepts/extend-kubernetes/operator/
* Operator SDK: https://github.com/operator-framework/operator-sdk Enables
  developers to build Operators based on their expertise without requiring
  knowledge of Kubernetes API complexities.
* Operator Lifecycle Manager:
  https://github.com/operator-framework/operator-lifecycle-manager Oversees
  installation, updates, and management of the lifecycle of all of the Operators
  (and their associated services) running across a Kubernetes cluster.
* Registry for Operators: https://operatorhub.io/



## X-Request-ID HowTo

- Should be set at ingress, much infrastructure will do automatically.
- Value is 20-128 alphanumerical characters and the symbols +, =, / and -
- Sometimes its a UUID, but not always
- Can be used by Tracing
  - https://www.envoyproxy.io/docs/envoy/v1.6.0/intro/arch_overview/tracing

docker-compose emulation:
- https://codeburst.io/replicate-kubernetes-ingress-locally-with-docker-compose-2872e650af6b

### Go HTTP middleware (fallback if not set at ingress)

- https://github.com/zenazn/goji/blob/master/web/middleware/request_id.go

### Vanilla Nginx

- https://www.nginx.com/blog/application-tracing-nginx-plus/

### ingress-nginx

Using a ConfigMap, or an annotation, add header value:
      X-Request-ID: $req_id

- `$req_id` is an ingress-nginx specific value set to the incoming ID if it has
  one, generated if it does not. Defined in nginx.tmpl:
- https://github.com/kubernetes/ingress-nginx/blob/e5aaf1563931db5a2e9d1715ede801fe2eb8c588/rootfs/etc/nginx/template/nginx.tmpl#L305-L312

#### set with ConfigMap

Applying a custom header (generic):
- https://github.com/kubernetes/ingress-nginx/tree/master/docs/examples/customization/custom-headers#custom-headers

#### set with Annotation

      nginx.ingress.kubernetes.io/configuration-snippet: |
        more_set_headers "Request-Id: $req_id";
- https://github.com/kubernetes/ingress-nginx/blob/c60ed24f4b3f57541adcc14671d606968b58e4ba/docs/user-guide/annotations.md#configuration-snippet

      apiVersion: networking.k8s.io/v1beta1
      kind: Ingress
      metadata:
	name: nginx-configuration-snippet
	annotations:
	  nginx.ingress.kubernetes.io/configuration-snippet: |
	    more_set_headers "X-Request-Id: $req_id";
- https://github.com/kubernetes/ingress-nginx/blob/master/docs/examples/customization/configuration-snippets/ingress.yaml


## object formats

- ingress: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.16/#ingress-v1beta1-networking-k8s-io

##

XXX https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md
XXX http://github.com/kubernetes-sigs/apiserver-builder-alpha/blob/master/docs/concepts/api_building_overview.md
XXX https://kubernetes.io/docs/tasks/access-kubernetes-api/custom-resources/custom-resource-definitions/


https://blog.tilt.dev/2019/08/21/why-does-developing-on-kubernetes-suck.html

https://github.com/vmware-tanzu/octant
https://github.com/pulumi/kubespy
https://github.com/astefanutti/kubebox
https://docs.tilt.dev/faq.html#q-how-do-i-set-up-tilt-to-use-microk8s
https://www.bluematador.com/blog/kubernetes-events-explained

https://docs.tilt.dev/choosing_clusters.html
- microk8s:
   XXX what does this do?
sudo microk8s.kubectl config view --flatten > ~/.kube/microk8s-config && \
KUBECONFIG=~/.kube/microk8s-config:~/.kube/config kubectl config view --flatten > ~/.kube/temp-config && \
mv ~/.kube/temp-config ~/.kube/config && \
kubectl config use-context microk8s
- kind: XXX maybe faster than microk8s?
  - https://kind.sigs.k8s.io/
- k3d/k3s: very fast!


- https://www.datadoghq.com/blog/go-logging/#implement-a-standard-logging-interface

https://github.com/labstack/echo
- don't like the non-core api signatures, but read its setup, see what there is
  to learn

kubectl run --image=cloudhero/fakelogs fakelogs

https://www.digitalocean.com/community/tutorials/how-to-set-up-an-elasticsearch-fluentd-and-kibana-efk-logging-stack-on-kubernetes

https://github.com/kubernetes/kubernetes/tree/master/cluster/addons/fluentd-elasticsearch#running-efk-stack-in-production

https://github.com/docker/labs/tree/master/developer-tools/nodejs/porting

https://github.com/docker/labs/blob/master/12factor/README.md (edited) 

https://github.com/docker/labs/tree/master/networking

https://hub.helm.sh/charts/ibm-charts/ibm-nodejs-express

https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run

https://github.com/ubuntu/microk8s/issues/704#issuecomment-538740318 (edited) 

https://github.com/ubuntu/microk8s/issues/390#issuecomment-477550892 (edited) 

https://kubernetes.io/docs/reference/kubectl/conventions/#generators

XXX https://www.digitalocean.com/resources/kubernetes/

- https://www.digitalocean.com/community/tutorials/how-to-build-and-deploy-a-node-js-application-to-digitalocean-kubernetes-using-semaphore-continuous-integration-and-delivery

- https://learnk8s.io/nodejs-kubernetes-guide/

https://gardener.cloud/050-tutorials/content/howto/prometheus/

https://kubernetes.io/docs/reference/kubectl/cheatsheet/

https://unofficial-kubernetes.readthedocs.io/en/latest/user-guide/kubectl-cheatsheet/

## Creating/destroying

- https://medium.com/bitnami-perspectives/imperative-declarative-and-a-few-kubectl-tricks-9d6deabdde
- https://www.digitalocean.com/community/tutorials/how-to-set-up-an-elasticsearch-fluentd-and-kibana-efk-logging-stack-on-kubernetes

XXX Docker EXPOSE in Dockerfile not get used by kube?

defined generator:
- https://kubernetes.io/docs/reference/kubectl/conventions/#generators


## docker-compose

Can use instead of K8s, but might need to setup Ingress:
- https://github.com/jwilder/nginx-proxy/blob/master/README.md#docker-compose

## Digital Ocean

## minikube

- https://kubernetes.io/docs/tasks/tools/install-minikube/
  - https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-linux
  - https://kubernetes.io/docs/tasks/tools/install-minikube/#install-minikube-using-a-package
      - dpkg -i
    - https://minikube.sigs.k8s.io/docs/start/linux/
      - https://www.virtualbox.org/wiki/Downloads
      - `minikube config set vm-driver virtualbox`
      - `minikube delete`
      - `minikube start`
- some recommend virtualbox-ext-pack but I'll wait to see if its needed

```sh
# 1.16 is too bleeding edge, use 1.15
# beware: (over)writes ~/.kube/config ...
minikube start --kubernetes-version=1.15.0
# makes registry unnecessary, but local docker is weird
eval $(minikube docker-env)
```


# minikube registry.... but didn't work,
- docker push $(minikube ip):5000/test-img
- https://developers.redhat.com/blog/2019/07/11/deploying-an-internal-container-registry-with-minikube-add-ons/
- if I port-forward to 80 on minikube ip, and add the
  full reg name registry.kube-system.svc.cluster.local to
  /etc/hosts ... this might work
XXX https://minikube.sigs.k8s.io/docs/tasks/docker_registry/

# minikube efk - Elk-Fluentd-Kibana
```
minikube addons enable efk
# ... wait for heavy images to pull
```


XXX kubectl create deployment .... how is the port inside the container known?


## kubernetes tutorial

- https://kubernetes.io/docs/tutorials/kubernetes-basics/


```
minikube start --kubernetes-version=1.15.0

# port-forward dashboard, and open in browser
minikube dashboard
# ... just print the url
minikube dashboard --url

# show services and the node port
minikube service list
# should open service, but only if it has a NodePort
minikube service -n NAMESPACE NAME
XXX try it out

# port-forward to dashboard manually
kubectl get services -A
kubectl -n kubernetes-dashboard port-forward service/kubernetes-dashboard 80
kubectl -n NAMESPACE port-forward service/NAME PORT # general form

# port-forward using api proxy
kubectl proxy # Starting to serve on 127.0.0.1:8001
curl http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/kubernetes-dashboard/proxy
curl http://localhost:8001/api/v1/namespaces/NAMESPACE/pods/POD/proxy
curl http://localhost:8001/api/v1/namespaces/NAMESPACE/services/SERVICE/proxy
curl --insecure https://$(minikube ip):8443/api/v1/namespaces/default/pods/
  # pretty sure last fails due to lack of auth
```
full docs for api proxy include specifying the port, and using https instead
of http:
- https://kubernetes.io/docs/tasks/access-application-cluster/access-cluster/#manually-constructing-apiserver-proxy-urls

kubectl port-forward is likely better


# port-forward using minikube https port
kubectl config view -ojsonpath='{..server}'
# https://127.0.0.1:16443        - snap microk8s
# https://192.168.99.106:8443    - minikube, but "403 forbidden" - auth how?

kubectl get -A services,pods,nodes,namespaces,endpoints,\
deployments,daemonsets,apiservices,ingresses,volumeattachments
XXX minikube addons enable registry  # NOT USEFUL, AFAICT
XXX try again with create deployment, see what it takes
minikube status
minikube inspect
minikube update-check
minikube logs
docker run -it --rm gcr.io/google-samples/kubernetes-bootcamp:v1 bash

kubectl delete deployment kubernetes-bootcamp

# did not work to deploy, suspect because I had to use an external IP to tag
# but the tag doesn't have that name in the internal registry, because its
# IP is different...
docker image tag nodeserver-run:1.0.0 $(minikube ip):5000/nodeserver-run:1.0.0
docker image push $(minikube ip):5000/nodeserver-run:1.0.0
# dockerhub push did work
docker tag nodeserver-run:1.0.0 octet/nodeserver-run:1.0.0
docker push octet/nodeserver-run:1.0.0

# for making kube API show up locally
kubectl proxy

# Which worked? both, I think
kubectl create deployment kubernetes-bootcamp --image octet/nodeserver-run:1.0.0 --port 3000
kubectl create deployment kubernetes-bootcamp --image gcr.io/google-samples/kubernetes-bootcamp:v1

# To see pod's port locally (it uses 3000 internally)
kubectl port-forward kubernetes-bootcamp-75bccb7d87-wkxgj 3000

kubectl describe node

# Partially worked... didn't fill in the ExternalIP, but is reachable
# anyhow using the minikube IP
kubectl expose deployment/kubernetes-bootcamp --type=NodePort --port=8080
kubectl get services
kubectl describe services
curl http://$(minikube ip):$(kubectl get service kubernetes-bootcamp -o=jsonpath='{.spec.ports[0].nodePort}')

kubectl describe deployments
... see selector label
kubectl get -A pods -l app=kubernetes-bootcamp
kubectl get -A services -l app=kubernetes-bootcamp

# (label was run= for tutorial)

export NAME=$(kubectl get pods -ojsonpath="{..metadata.name}")
kubectl label pod $NAME sam=hello
kubectl describe pods $NAME

# kubectl delete a pod... and the deployment will make a new one

kubectl get deployment -ojsonpath='{..name}'
kubectl scale deployment kubernetes-bootcamp --replicas=4
kubectl get -owide

# how does service check a pod is available and should have
# traffic load balanced into it?

XXX minikube tunnel: tunnel creates a route to services deployed with type
LoadBalancer and sets their Ingress to their ClusterIP


# Note: kubectl run has a --expose to run and expose

## Completion setup

Most K8s tools will generate completion:
```
source <(kubectl completion zsh)
source <(helm completion zsh)
source <(minikube completion zsh)
```


## microk8s via snap

helm requires 1.15, 1.16 does not work. docker-for-desktop has 1.14.7.

start, stop, and cleanup:
```
snap install microk8s --classic --channel=1.15/stable
microk8s.start        # takes a couple minutes to start
microk8s.status --wait-ready
snap alias microk8s.kubectl kubectl
 -or-
microk8s.kubectl config view --raw > $HOME/.kube/config
microk8s.enable dns

# sets back to default
sudo microk8s.reset --destroy-storage
# saves state... I think!
microk8s.stop

snap unalias kubectl
snap remove microk8s
```


microk8s.inspect recommends stuff..

> WARNING:  IPtables FORWARD policy is DROP. Consider enabling
> traffic forwarding with:
	sudo iptables -P FORWARD ACCEPT
This means that my external IPs won't forward into k8s? yes
> The change can be made persistent with:
	sudo apt-get install iptables-persistent
Don't want. My pods can’t reach the internet or each other but my
MicroK8s host machine can. I want to keep things inside my laptop.

WARNING:  Docker is installed.
File "/etc/docker/daemon.json" does not exist.
You should create it and add the following lines:
{
    "insecure-registries" : ["localhost:32000"]
}
and then restart docker with: sudo systemctl restart docker
```

  --- where did I get docker from! it's docker-ci, there is also
  docker.io :-( latter is recommended by ubuntu, it seems:
  sudo apt-get install docker.io, https://microk8s.io/docs/working

  -- see https://github.com/ubuntu/microk8s/issues/287#issuecomment-456376660
  1. above json, then "tag and push to the registry" -- how?
  2. docker -H unix:///var/snap/microk8s/current/docker.sock ....
     SR: or DOCKERHOST=unix:...?
  3. use microk8s.docker
    ... uh, oh, they said they replaced dockerd with containerd,
    so should use option 1....

```sh
docker save nodeserver-run:1.0.0 > ../nodeserver-run.tar
microk8s.ctr -n k8s.io image import nodeserver-run.tar
```

microk8s.ctr -n k8s.io c ls


docker tag nodeserver-run:1.0.0 localhost:32000/nodeserver-run
docker push localhost:32000/nodeserver-run
helm install --name nodeserver \
  --set image.repository=localhost:32000/nodeserver-run  chart/nodeserver


https://github.com/ubuntu/microk8s/issues/349#issuecomment-471411326

docker build -t org.myorg/myimage .
docker tag org.myorg/myimage localhost:32000/org.myorg/myimage
docker push localhost:32000/org.myorg/myimage
helm install --name mychart --set image.repository=localhost:32000/org.myorg/myimage  helm-chart/mychart

https://microk8s.io/docs/working

removing:
microk8s.reset
snap remove microk8s

microk8s.enable prometheus

find NAME of grafana: kubectl get pods --namespace monitoring -l"app=grafana"
port forward: kubectl --namespace monitoring port-forward grafana-7789c44cc7-c5m7f 3000
  ... requires name/password...

seems to be proxied via apiserver:
- https://127.0.0.1:16443/api/v1/namespaces/kube-system/services/monitoring-grafana/proxy
  - needs https...
- http://127.0.0.1:8001/api/v1/namespaces/kube-system/services/monitoring-grafana/proxy
  - no https!
- pass: /var/snap/microk8s/current/credentials/basic_auth.csv

also: /var/snap/microk8s/current/credentials/known_tokens.csv

Logs: /var/log/pods /var/log/containers

`SNAP_DATA` is /var/snap/microk8s/current

List services:
- http://127.0.0.1:8001/api/v1/namespaces/kube-system/services

prometheus-k8s.monitoring:9090 is the "name"

-- might have needed to enable dns?

https://github.com/ubuntu/microk8s/issues/349
- summary "use a registry"


microk8s.config:
- cluster?
- context?

microk8s addons:
cilium: ?
linkerd: ?
jaeger: ?
rbac: ?
prometheus: ?
dns: CoreDNS replaces kube-dns, looks like it is standard in newer k8s?
- https://microk8s.io/docs/addon-dns
- supposed to be default in microk8s>=1.15...
fluentd: ?
storage: enabled
- registry depends on this
- /var/snap/microk8s/common/default-storage/
- prometheus and container registry store things here
gpu: ?
registry:
> Deploy a private image registry and expose it on localhost:32000
- https://microk8s.io/docs/working
knative: serveless on kubernetes
dashboard:
- Deploy Kubernetes dashboard as well as Grafana and InfluxDB. To access
  Grafana point your browser to the url reported by microk8s.kubectl
  cluster-info. Access the dashboard with the default token found with
  microk8s.kubectl -n kube-system get secret and microk8s.kubectl -n
  kube-system describe secret default-token-{xxxx}.
- https://microk8s.io/docs/addon-dashboard

^--- maybe alternative to using helm to install dashboard?

ingress: ?
metrics-server: ?
istio: ?

^--- what are they all?
dashboard and prometheus sound interesting
I enabled registry
storage, how?

microk8s.enable/disable SVC

microk8s.kubectl top pods -n monitoring


#### Kibana

- keep proxy running:
```
% kubectl proxy
Starting to serve on 127.0.0.1:8001
```

- enable: `microk8s.enable fluentd` (does all of EFK)

This might take a while, like ~10 minutes, to come up,
while java burns 100% CPU.
- kibana: http://127.0.0.1:8001/api/v1/namespaces/kube-system/services/kibana-logging/proxy

Logs need partitioning by format... so mixing morgan
and json is probably not a good idea.  Kibana looks like
it has an Apache Log ingester, that would likely do
morgan. Might need Filebeat. There might be standard
dashboards for these logs.

some notes here, but out of date:
- https://github.com/ubuntu/microk8s/issues/310
- for example `/var/log/containers/*.log` are now links
  to `/var/log/pods/POD/NAME/0.log`.
- kibana picks them up... now to see if it can filter
  them: ...`"users":["Lisa","Jiro"],"msg":"from Pino"}`

kubectl get configmaps -A

XXX how to use secrets to store https credentials


- run express app:
```
% kubectl run node-pino \
  --image octet/nodeserver-run:1.0.0-pino \
  --expose=true --port=3000
kubectl run --generator=deployment/apps.v1 is DEPRECATED
and will be removed in a future version. Use kubectl run
--generator=run-pod/v1 or kubectl create instead.
service/node-pino created
deployment.apps/node-pino created
```

- hit it through the service proxy:
  - http://127.0.0.1:8001/api/v1/namespaces/default/services/node-pino/proxy/

- logs: `/var/log/pods/default_node-pino-.../node-pino/0.log`

/var/snap/microk8s/common/run/containerd/io.containerd.runtime.v1.linux/k8s.io/943594a0891a3e080da861bd79f38f4308699f1b420efb4c23bb142fed7715c5/rootfs/app/fluentd-elasticsearch/templates/configmaps.yaml:    # A line in the Docker log file might look like this JSON:
/var/snap/microk8s/common/var/lib/kubelet/pods/3943eb0e-0725-11ea-9700-c8f733db8c97/volumes/kubernetes.io~configmap/config-volume/..2019_11_14_21_25_04.069886171/containers.input.conf:# A line in the Docker log file might look like this JSON:
/var/snap/microk8s/common/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/318/fs/app/fluentd-elasticsearch/templates/configmaps.yaml:    # A line in the Docker log file might look like this JSON:


docker info --format '{{.LoggingDriver}}'
docker inspect -f '{{.HostConfig.LogConfig.Type}}' <CONTAINER>

confirm container log driver

Note format seems semi-standard, it's used by kibana's
internal logging:
```
2019-11-13T14:32:03.431016845-08:00 stdout F
{
  "level": 30,
  "time": 1573684323430,
  "pid": 17,
  "hostname": "node-pino-7475d57c7c-9r4nq",
  "name": "from-PINO",
  "req": {
    "id": 2,
    "method": "GET",
    "url": "/stylesheets/style.css",
    "headers": {
      "host": "127.0.0.1:8001",
      "user-agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.97 Safari/537.36",
      "accept": "text/css,*/*;q=0.1",
      "accept-encoding": "gzip, deflate, br",
      "accept-language": "en,fr;q=0.9",
      "dnt": "1",
      "if-modified-since": "Wed, 30 Oct 2019 20:57:41 GMT",
      "if-none-match": "W/\"6f-16e1e75b588\"",
      "referer": "http://127.0.0.1:8001/api/v1/namespaces/default/services/node-pino/proxy/",
      "sec-fetch-mode": "no-cors",
      "sec-fetch-site": "same-origin",
      "x-forwarded-for": "127.0.0.1, 127.0.0.1",
      "x-forwarded-uri": "/api/v1/namespaces/default/services/node-pino/proxy/stylesheets/style.css"
    },
    "remoteAddress": "::ffff:10.1.1.1",
    "remotePort": 38144
  },
  "res": {
    "statusCode": 304,
    "headers": {
      "x-powered-by": "Express",
      "accept-ranges": "bytes",
      "cache-control": "public, max-age=0",
      "last-modified": "Wed, 30 Oct 2019 20:57:41 GMT",
      "etag": "W/\"6f-16e1e75b588\""
    }
  },
  "responseTime": 3,
  "msg": "request completed",
  "v": 1
}

2019-11-13T14:21:19.910429988-08:00 stdout F
{
  "type": "response",
  "@timestamp": "2019-11-13T22:21:19Z",
  "tags": [],
  "pid": 1,
  "method": "post",
  "statusCode": 200,
  "req": {
    "url": "/api/console/proxy?path=_aliases&method=GET",
    "method": "post",
    "headers": {
      "host": "127.0.0.1:8001",
      "user-agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.97 Safari/537.36",
      "content-length": "0",
      "accept": "text/plain, */*; q=0.01",
      "accept-encoding": "gzip, deflate, br",
      "accept-language": "en,fr;q=0.9",
      "dnt": "1",
      "kbn-version": "6.3.2",
      "origin": "http://127.0.0.1:8001",
      "referer": "http://127.0.0.1:8001/api/v1/namespaces/kube-system/services/kibana-logging/proxy/app/kibana",
      "sec-fetch-mode": "cors",
      "sec-fetch-site": "same-origin",
      "x-forwarded-for": "127.0.0.1, 127.0.0.1",
      "x-forwarded-uri": "/api/v1/namespaces/kube-system/services/kibana-logging/proxy/api/console/proxy"
    },
    "remoteAddress": "10.1.1.1",
    "userAgent": "10.1.1.1",
    "referer": "http://127.0.0.1:8001/api/v1/namespaces/kube-system/services/kibana-logging/proxy/app/kibana"
  },
  "res": {
    "statusCode": 200,
    "responseTime": 7,
    "contentLength": 9
  },
  "message": "POST /api/console/proxy?path=_aliases&method=GET 200 7ms - 9.0B"
}
```

##

kubectl config: allow context and cluster create/delete/set


https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes

### kube daemons

(in microk8s these are all defined as systemd services)

- etcd:
  - https://coreos.com/etcd/docs/latest/v2/configuration.html
  - used by lots of things...
- kube-apiserver:
  - saves state in etcd, and is central coordinating point for kube
  - kubectl is the cli client
  - must be a go lib to talk to it, where?
  - https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/
- kube-controller-manager:
  - it watches the api to see changes, and acts on it to achieve desired state
  - still not clear... are controllers in-process with the controller-manager,
    or are they seperate daemons?
  - https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/
  - DO: cloud-controller-manager inaddition, or replacement? specific cloud provider
    aware
- kube-scheduler:
  - schedules workloads on nodes, according to workload's requirements, and current
    capacity and scheduled loads on all the nodes
  - https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/
- kubelet:
  - one per node
  - https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/
- kube-proxy:
  - one per node
  - https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/
- cni?




https://blog.gruntwork.io/gracefully-shutting-down-pods-in-a-kubernetes-cluster-328aecec90d

## Kubernetes networking

- https://medium.com/google-cloud/understanding-kubernetes-networking-pods-7117dd28727


minikube IP has IP on VM's host network
```
minikube ip
# 192.168.99.106
ip addr show scope link
# wlp1s0: inet 192.168.0.181/24
```

```
kubectl get -A pods -owide
NAME                                         IP              NAMESPACE
   core infrastructure that runs the cluster, so it runs on the node?
etcd-minikube                                192.168.99.106  kube-system
kube-addon-manager-minikube                  192.168.99.106  kube-system
kube-apiserver-minikube                      192.168.99.106  kube-system
kube-controller-manager-minikube             192.168.99.106  kube-system
kube-proxy-zgps8                             192.168.99.106  kube-system
kube-scheduler-minikube                      192.168.99.106  kube-system
storage-provisioner                          192.168.99.106  kube-system
   two pods, each have
coredns-5c98db65d4-kvqlf                     172.17.0.3      kube-system
coredns-5c98db65d4-tkk5r                     172.17.0.2      kube-system
registry-gzwcd                               172.17.0.5      kube-system
registry-proxy-244n5                         172.17.0.4      kube-system
dashboard-metrics-scraper-6c554969c6-5nlm5   172.17.0.6      kubernetes-dashboard
kubernetes-dashboard-74f5d74fd7-7pc42        172.17.0.7      kubernetes-dashboard

kubectl get services -A
NAMESPACE              NAME                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
default                kubernetes                  ClusterIP   10.96.0.1       <none>        443/TCP
kube-system            kube-dns                    ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP,9153/TCP
kube-system            registry                    ClusterIP   10.97.6.197     <none>        80/TCP
kubernetes-dashboard   dashboard-metrics-scraper   ClusterIP   10.108.99.232   <none>        8000/TCP
kubernetes-dashboard   kubernetes-dashboard        ClusterIP   10.106.23.196   <none>        80/TCP
```

172.17.x.y/16 is the pod network, pods can talk to each directly on it

10 is service network, its used to abstract away the ephemeral pod's addr
   ClusterIP is the service type

?? is the node network, its how the nodes can communicate to each other
   NodePort is the service type, it listens on the service network,
   and _also_ on the node's interface/network. PORT will be X:Y, where
   X is on the cluster-ip (aka svc network) and Y is on the node. I think
   that Y will be same on all nodes in cluster, and that connecting to Y
   on a node does _not_ mean that you get a pod on that node... the
   svc (kube-proxy?) will pick a pod, maybe on another node.

unknown is the external-ip, its what should be used outside of the cluster
   LoadBalancer is the service type, and it requires cloud providers to set
   it up, its what gets a domain name, and what clients connect to.
   Limitations: You cannot configure the lb to terminate https traffic. You
   can’t do virtual hosts or path-based routing, so you can’t use a single load
   balancer to proxy to multiple services in any practically useful way. 

XXX what will minikube do if I try?

Ingress controller fixes above, the svs should be NodePort, and the Ingress can
do TLS termination, virtual hosts, and path-based routing. It can easily set up
a load balancer to handle multiple backend services.

- https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/

NOTE: coredns in minikub won't resolv names with dots unless they are full
  SERVICE.NAMESPACE.svc.cluster.local

10's are /24, according to eth0, but it looks from cluster IP they are /8


containers run with a 172.17.x.y addr, and route to each other thru docker0
XXX These might not be able to route outside of the "node"/docker daemon.
XXX I believe if a pod has multiple containers (side-car?) they will both be on
same 172.17.x.y addr, and will also be able to connect to each on localhost,
but whether 127.0.0.1, or each on a different 127.0.0.z, I don't know. They
share a port number space.

10. are cluster wide, and this IP network would be shared across multiple
nodes, but I don't see that because I have one node with minikube

https://kccna18.sched.com/event/GrWx/container-networking-from-scratch-kristen-jacobs-oracle



minikube vm:
eth0: 10.0.2.15/24
eth1: 192.168.99.106/24
docker0: 172.17.0.1/16

pod coredns-5c98db65d4-kvqlf:
eth0: 10.0.2.15/24



# cluster has an internal 10. network, for inter-pod connections
10.

### Nodes

A host that can run containers, it has
- a container runtime... docker, rkt, runc, containerd?
- a kubelet, controls the runtime, and communicates with kube-apiserver,
  etcd (directly?), and ... that's it?
- a kube-proxy, sets up networking, and does TCP forwarding of requests to
  containers?

### Objects and Workloads

Pod:
- consist of containers that operate closely together, share a life cycle,
  and should always be scheduled on the same node
- usually one main container, and maybe some helpers
  - db goes in the pod?
- uses not supposed to manage them themselves... !?
- often made from a "pod template"...

Replication Controllers:
- controller is an "object" (daemon? thing in the kube api REST ifx?) that
  defines a pod template and control parameters to scale identical replicas of a pod
- actually... I think its a part of the kube-controller-manger.. maybe?
Replication Sets:
- v2 of replication controller that is more flexible (how?)

> Like pods, both replication controllers and replication sets are rarely the
> units you will work with directly.

Deployments:
- How users describe workloads... use replication sets but add lifecycle
  management.
> deployments will likely be the type of Kubernetes object you work with most
> frequently

Stateful Sets:
> specialized pod controllers that offer ordering and uniqueness guarantees.
> Primarily, these are used to have more fine-grained control when you have
> special requirements related to deployment ordering, persistent data, or
> stable networking. For instance, stateful sets are often associated with
> data-oriented applications, like databases, which need access to the same
> volumes even if rescheduled to a new node.

Daemon Sets
> specialized pod controllers that run a copy of a pod on each node in the
> cluster (or a subset, if specified).  Collecting and forwarding logs,
> aggregating metrics, and running services that increase the capabilities of
> the node itself are popular candidates for daemon sets

Jobs and Cron Jobs
- basically cron jobs run by the system
- how are they set? who runs them?

### Service
- a service is a component that acts as a basic internal load balancer and
  ambassador for pods. A service groups together logical collections of pods
  that perform the same function to present them as a single entity
- IP is stable, even as pods come and go
> Any time you need to provide access to one or more pods to another
> application or to external consumers, you should configure a service. For
> instance, if you have a set of pods running web servers that should be
> accessible from the internet, a service will provide the necessary
> abstraction. Likewise, if your web servers need to store and retrieve data,
> you would want to configure an internal service to give them access to your
> database pods.

> Although services, by default, are only available using an internally
> routable IP address, they can be made available outside of the cluster by
> choosing one of several strategies. The NodePort configuration works by
> opening a static port on each node’s external networking interface. Traffic
> to the external port will be routed automatically to the appropriate pods
> using an internal cluster IP service.

> Alternatively, the LoadBalancer service type creates an external load
> balancer to route to the service using a cloud provider’s Kubernetes load
> balancer integration. The cloud controller manager will create the
> appropriate resource and configure it using the internal service service
> addresses


### Volumes and Persistent Volumes

Volumes:
- native kube ability to share storage INSIDE a pod, volume is destroyed when
  a pod is terminated

Persistent volumes:
- ... persistent :-)
- DO thing? native kube?

### Labels and Annotations

labels:
- can be put on many kube objects, controllers act on labelled pods, services
  route to labelled pods, ...
- are a set of key=value pair, keys are unique

annotations:
- like labels, but not used for selecting them, sounds like an extension
  framework? maybe things like helm use them?

## DNS

- https://www.digitalocean.com/community/tutorials/an-introduction-to-the-kubernetes-dns-service
- https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/

... Not clear how I can see if CoreDNS or kube-dns is running, and how I can
get all DNS entries

## play-with-kubernetes.com -- looks really good!

https://training.play-with-kubernetes.com/kubernetes-workshop/


https://melissapalmer.github.io/devops/2018/12/14/app-deployment-from-1vm-k8s.html


https://unofficial-kubernetes.readthedocs.io/en/latest/user-guide/kubectl-cheatsheet/
- has a list of resources for kubectl get

kubectl get services pods deployments




##

https://www.replex.io/blog/how-to-install-access-and-add-heapster-metrics-to-the-kubernetes-dashboard


Overview: microk8s.kubectl cluster-info

## helm

- https://github.com/alexellis/helm3-expressjs-tutorial
- https://www.digitalocean.com/community/tutorials/how-to-install-software-on-kubernetes-clusters-with-the-helm-package-manager
