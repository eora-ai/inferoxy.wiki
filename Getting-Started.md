## Requirements
You can run Inferoxy locally on a single machine or [k8s](https://kubernetes.io/) cluster. 
To run Inferoxy, you should have a minimum of **4GB RAM** and CPU or GPU device depending on your speed/cost trade-off.

## Basic commands

## Local run
To run locally you should use Inferoxy Docker image. The last version you can find 
[here](https://github.com/eora-ai/inferoxy/releases).
```bash
docker pull public.registry.visionhub.ru/inferoxy:v1.0.4
```
After image is pulled we need to make basic configuration using .env file
```env
# .env
CLOUD_CLIENT=docker
TASK_MANAGER_DOCKER_CONFIG_NETWORK=inferoxy
TASK_MANAGER_DOCKER_CONFIG_REGISTRY=
TASK_MANAGER_DOCKER_CONFIG_LOGIN=
TASK_MANAGER_DOCKER_CONFIG_PASSWORD=
MODEL_STORAGE_DATABASE_HOST=redis
MODEL_STORAGE_DATABASE_PORT=6379
MODEL_STORAGE_DATABASE_NUMBER=0
LOGGING_LEVEL=INFO
```
The next step is to create `inferoxy` docker network.
```bash
docker network create inferoxy
```
Now we should run Redis in this network. Redis is needed to store information about models.
```bash
docker run -d --network inferoxy --name redis redis:latest
```
Create `models.yaml` file with simple set of models. You can read about `models.yaml` [[here|Persistent model information]].
```yaml
stub:
  address: public.registry.visionhub.ru/models/stub:v5
  batch_size: 256
  run_on_gpu: False
  stateless: True
```

Now we can start Inferoxy:
```bash
docker run -d --env-file .env 
	-v /var/run/docker.sock:/var/run/docker.sock \
	-p 7787:7787 -p 7788:7788 -p 8000:8000 -p 8698:8698\
	--name inferoxy --rm \
	--network inferoxy \
	-v $(shell pwd)/models.yaml:/etc/inferoxy/models.yaml \
	public.registry.visionhub.ru/inferoxy:${INFEROXY_VERSION}
```