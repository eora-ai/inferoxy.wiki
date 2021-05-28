# Deploy on Kubernetes

[[_TOC_]]

## Prerequirements

### Cluster

Before start Inferoxy in k8s you should have a managed cluster, for example in [AWS EKS](https://aws.amazon.com/ru/eks/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc&eks-blogs.sort-by=item.additionalFields.createdDate&eks-blogs.sort-order=desc). 
To run inferoxy you should have at least one CPU node with 4 GB free RAM.
Also, if you want to make GPU inference, you should have GPU nodes in a cluster. To add gpu instances in AWS EKS you can read [this tutorial](https://eksctl.io/usage/gpu-support/) 

### Local software

You should have installed `kubectl` and some text editor.

## Create test environment

Before we start let create sandbox namespace in k8s.

```bash
kubectl create namespace sandbox
```

## Start redis deployment

Firstly we need to start redis deployment and service.


```yaml
# redis_service.yaml
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    app: redis
  name: redis
spec:
  ports:
  - name: "6379"
    port: 6379
    targetPort: 6379
  selector:
    app: redis
status:
  loadBalancer: {}
```

```yaml
# redis_deployment.yaml
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
spec:
  selector:
    matchLabels:
      app: redis
  replicas: 1
  template:
    metadata:
      labels:
        app: redis
    spec:
      nodeSelector:
        cpu-instance: "TRUE"
      containers:
      - name: redis
        image: redis
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
        ports:
        - containerPort: 6379
```

After redis configuration files are created we can easily start redis.
```bash
kubectl -n sandbox apply -f redis_deployment.yaml
kubectl -n sandbox apply -f redis_service.yaml
```

## Create config map

After Redis is created we can setup Inferoxy.
We need to create [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) file.

```yaml
# inferoxy_config.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: inferoxy-config
  namespace: sandbox
data:
  CLOUD_CLIENT: kube
  LOGGING_LEVEL: INFO

  TASK_MANAGER_KUBE_CONFIG_ADDRESS: <ADDRESS OF YOUR CLUSTER ENDPOINT>
  TASK_MANAGER_KUBE_CONFIG_NAMESPACE: sandbox
  MODEL_STORAGE_DATABASE_HOST: redis
  MODEL_STORAGE_DATABASE_PORT: "6379"
  MODEL_STORAGE_DATABASE_NUMBER: "0"
```

Now  we need to apply config map to cluster.

```bash
kubectl -n sandbox apply -f inferoxy_config.yaml
```

## Create k8s access tokens

Now we need to create access token. Inferoxy use this token to create pods with models.

Firstly, we need to create service account.

```bash
kubectl -n sandbox apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: model-starter
EOF
```

Now we need to create role with read-write access to pods.

```bash
kubectl -n sandbox create role read-write-pods --verb=get,list,create,update,patch,delete --resource=pods
```

Now we need to connect role with account using role-binding.

```bash
kubectl -n sandbox create rolebinding model-starter-binding --role=read-write-pods --serviceaccount=sandbox:model-starter
```

Now we need to get token for the token.

```bash
kubectl get serviceaccounts/model-starter -o yaml
>>> apiVersion: v1
>>> kind: ServiceAccount
>>> metadata:
>>>   annotations:
>>>     kubectl.kubernetes.io/last-applied-configuration: |
>>>       {"apiVersion":"v1","kind":"ServiceAccount","metadata":{"annotations":{},"name":"model-starter","namespace":"default"}}
>>>   creationTimestamp: "2020-04-30T09:21:08Z"
>>>   name: model-starter
>>>   namespace: default
>>>   resourceVersion: "786177"
>>>   selfLink: /api/v1/namespaces/default/serviceaccounts/model-starter
>>>   uid: 86510666-f4d5-4404-8b52-6d48585182bd
>>> secrets:
>>> - name: model-starter-token-bgwp2


kubectl describe secret/model-starter-token-bgwp2
>>> Name:         model-starter-token-bgwp2
>>> Namespace:    default
>>> Labels:       <none>
>>> Annotations:  kubernetes.io/service-account.name: model-starter
>>>               kubernetes.io/service-account.uid: 86510666-f4d5-4404-8b52-6d48585182bd
>>> 
>>> Type:  kubernetes.io/service-account-token
>>> 
>>> Data
>>> ====
>>> ca.crt:     1025 bytes
>>> namespace:  7 bytes
>>> token:      <*your token here*>
```

After we obtain a token we need to pass it to inferoxy as a ENV variable.

```bash
kubectl -n sandbox create secret generic service-account-token --from-literal=token="<your token here>"
```

## Create inferoxy service

After configuration is created we need to create inferoxy service.

```yaml
# inferoxy_service.yaml

apiVersion: v1
kind: Service
metadata:
  labels:
    app: inferoxy
  name: inferoxy
spec:
  ports:
  - name: zmq-sender-address
    port: 7788
    targetPort: 7788
  - name: zmq-listen-address
    port: 7787
    targetPort: 7787
  - name: restapi-address
    port: 8698
    targetPort: 8698
  - name: grpc-address
    port: 5051
    targetPort: 5051
  - name: admin-api
    port: 8000
    targetPort: 8000
  selector:
    app: inferoxy

```

Now we need to apply service.

```bash
kubectl -n sandbox apply -f inferoxy_service.yaml
```

## Create inferoxy deployment

Finally, we can create inferoxy deployment.

```yaml
# inferoxy_deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: inferoxy-deployment
  labels:
    app: inferoxy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: inferoxy
  template:
    metadata:
      labels:
        app: inferoxy
    spec:
      containers:
      - env:
        - name: KUBERNETES_API_TOKEN
          valueFrom:
              secretKeyRef:
                name: service-account-token
                key: token
        envFrom:
          - configMapRef:
              name: inferoxy-config
        image: registry.visionhub.ru/inferoxy:v1.0.4
        imagePullPolicy: Always
        name: inferoxy
        ports:
        - containerPort: 7788
        - containerPort: 7787
        - containerPort: 8698
        - containerPort: 5051
        - containerPort: 8000
        resources:
          limits:
            memory: 4Gi
      restartPolicy: Always
      imagePullSecrets:
      - name: visionhub-registry
```

```bash
kubectl -n sandbox apply -f inferoxy_deployment.yaml
```

## Next

- [Simple application using inferoxy](getting_started/simple_program_that_uses_inferoxy)
- [Advanced configuration](getting_started/configuration)

