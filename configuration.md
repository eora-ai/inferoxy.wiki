[[_TOC_]]

Important configuration variables are here
| Name            | Description |
| --------------- | -----------:|
| `LOGGING_LEVEL` | One of Level CRITICAL ERROR WARNING INFO DEBUG
| `CLOUD_CLIENT`  | If run localy, you should pass `docker`, if in k8s pass `kube`

Configuration made in a "tricky" way. We have a several configuration files. More concrete for each component we have a configuration `.yaml` file.
But for simplicity of configuration we made merging values from `.yaml` and from environment variables.
For example, we want to modify path to max model percent in `task_manager`. 
We have a sample config file in `task_manager`:
```yaml
load_analyzer:
  sleep_time: 3 
  trigger_pipeline:
    max_model_percent: 60
  running_mean:
    min_threshold: 5
    max_threshold: 10
    window_size: 20
  stateful_checker:
    keep_model: 30
```
So, to update `max_model_percent` we can set environment variable:
```
TASK_MANAGER_TRIGGER_PIPELINE_MAX_MODEL_PERCENT=30
```
We can see that name of the environment variable can be generalized as path to variable in `.yaml`.
```
{prefix}_{high_level}_{low_level}_{name_of_field}
```
Variable can be in any depth in `.yaml`.
By analogy with [docker registry configuration](https://docs.docker.com/registry/configuration/)

## Config files

### Task manager
Prefix: `TASK_MANAGER`
```yaml
zmq_input_address: "ipc:///tmp/batch_manager/result"
zmq_output_address: "ipc:///tmp/task_manager/result"
gpu_all: [1]
max_running_instances: 10

health_check:
  connection_idle_timeout: 10

load_analyzer:
  sleep_time: 3 
  trigger_pipeline:
    max_model_percent: 60
  running_mean:
    min_threshold: 5
    max_threshold: 10
    window_size: 20
  stateful_checker:
    keep_model: 30

models:
  ports:
    sender_open_addr: 5556
    receiver_open_addr: 5546
  zmq_config:
    sndhwm: 10
    rcvhwm: 10
    sndtimeo: 3600000 # ms
    rcvtimeo: 3 # ms

kube:
  create_timeout: 300
```

### Batch manager
Prefix: `BATCH_MANAGER`
```yaml
create_db_file: True
db_file: "/tmp/batch_manager/db"
send_batch_timeout: 0.1
zmq_input_address: "ipc:///tmp/batch_manager/input"
zmq_output_address: "ipc:///tmp/batch_manager/result"
```

### Debatch manager
Prefix: `DEBATCH_MANAGER`
```yaml
zmq_input_address: "ipc:///tmp/task_manager/result"
zmq_output_address: "ipc:///tmp/debatch_manager/result"
db_file: "/tmp/batch_manager/db"
create_db_file: true
send_batch_mapping_timeout: 0.3
```

### gRPC bridge
Prefix: `GRPC_BRIDGE`
```yaml
```

### Model storage
Prefix: `MODEL_STORAGE`
```yaml
address: "ipc:///tmp/model_storage"
```

### RestAPI bridge
Prefix: `RESTAPI_BRIDGE`
```yaml
batch_manager_address: ipc:///tmp/batch_manager/input
debatch_manager_address: ipc:///tmp/debatch_manager/result
model_storage_address: ipc:///tmp/model_storage
```

### ZMQ bridge
Prefix: `ZMQ_BRIDGE`
```yaml
batch_manager_address: ipc:///tmp/batch_manager/input
debatch_manager_address: ipc:///tmp/debatch_manager/result
model_storage_address: ipc:///tmp/model_storage

listen_address: "tcp://*:7787"
send_address: "tcp://*:7788"
```
