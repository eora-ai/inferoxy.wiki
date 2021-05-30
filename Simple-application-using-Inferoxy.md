Before we start you need to have running Inferoxy container localy or in [[k8s|Deploy on kubernetes]].

## Description
We will build a web app that counts number of people on a photo.
We will be using Python and [FastAPI](https://fastapi.tiangolo.com) and the latest Inferoxy version alongside with `public.registry.visionhub.ru/models/facedet_recognition:v5` model.
This model searches faces on an image and returns their bounding boxes with 5 landmarks.

## Requirements

- python 3.9
- docker 20.10.6 with docker-compose and nvidia-docker
- you should have GPU
- [fastapi 0.65.1](https://pypi.org/project/fastapi/0.65.1/) or latest
- [uvicorn 0.13.4](https://pypi.org/project/uvicorn/0.13.4/) or latest
- [python-multipart 0.0.5](https://pypi.org/project/python-multipart/0.0.5/) or latest version
- [Pillow 8.2.0](https://pypi.org/project/Pillow/8.2.0/) to open images
- [numpy 1.20.3](https://pypi.org/project/numpy/1.20.3) to read image in tensor

## Simple web application that receives image

We start by writing application that just receives an image and returns something.
Using FastAPI it is really easy.
But firstly we need to create development environment. We will use [pyenv](https://github.com/pyenv/pyenv), but you can use whatever you want.
```bash
>>> pyenv virtualenv 3.9.1 people_counter
Looking in links: /var/folders/gt/3mv4s7gn4wx6qm27yx6gn0jc0000gn/T/tmpxp8upefb
Requirement already satisfied: setuptools in /Users/andrey/.pyenv/versions/3.9.1/envs/people_counter/lib/python3.9/site-packages (49.2.1)
Requirement already satisfied: pip in /Users/andrey/.pyenv/versions/3.9.1/envs/people_counter/lib/python3.9/site-packages (20.2.3)
>>> pyenv activate people_counter
>>> pip install -U pip
```
Now we can install all required packages. Let's write `requirements.txt` file with all packages and versions 

```
numpy==1.20.3
fastapi==0.65.1
uvicorn==0.13.4
python-multipart==0.0.5
Pillow==8.2.0
```

Install requirements
```bash
>>> pip install -r requirements.txt
```

Now we can write our application. Let's start with a simple post method that receives text and returns it in the response

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/count")
def count_peoples(test: str):
    return test
```

Let's run our application
```bash
uvicorn --reload main:app
```
We can open [http://localhost:8000/docs](http://localhost:8000/docs) and test our application.

Now let's rewrite our `count_peoples` handler such that it can receive an image return file size.
```python
from fastapi import FastAPI, File

app = FastAPI()


@app.post("/count")
async def count_peoples(file: bytes = File(...)):
    return {"file_size": len(file)}
```

Now we need to convert the image to numpy ndarray:

```python
import io

import numpy as np
from PIL import Image

from fastapi import FastAPI, File

app = FastAPI()


def read_image(image: bytes) -> np.ndarray:
    arr = np.array(Image.open(io.BytesIO(image)))
    return arr


@app.post("/count")
async def count_peoples(image: bytes = File(...)):
    image_arr = read_image(image)
    return {"shape": image_arr.shape[0]}
```

## Make a Docker image and `docker-compose.yaml` with Redis and Inferoxy

Let's start with `Dockerfile` for our application
```dockerfile
FROM python:3.9

RUN pip install -U pip

WORKDIR app
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .
CMD ["uvicorn", "main:app"]
```

Next step is to write `docker-compose.yaml` file.
```yaml
version: "3.1"

services:
  app:
    build: .
    networks:
      - people-counter
    ports:
      - 8000:8000
  redis:
    image: redis
    networks:
      - people-counter
  inferoxy:
    networks:
      - people-counter
    image: public.registry.visionhub.ru/inferoxy:v1.0.4
    env_file:
      - .env.inferoxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./models.yaml:/etc/inferoxy/models.yaml

networks:
  people-counter:
    name: people-counter
```

How you can see from `docker-compose.yaml`, we need to define `models.yaml` and `.env.inferoxy`.

| models.yaml
```yaml
facedet-recognition:
  address: public.registry.visionhub.ru/models/facedet_recognition:v5
  batch_size: 1
  run_on_gpu: False
  stateless: True
```

| .env.inferoxy
```
CLOUD_CLIENT=docker
TASK_MANAGER_DOCKER_CONFIG_REGISTRY=
TASK_MANAGER_DOCKER_CONFIG_LOGIN=
TASK_MANAGER_DOCKER_CONFIG_PASSWORD=
TASK_MANAGER_DOCKER_CONFIG_NETWORK=people-counter
MODEL_STORAGE_DATABASE_HOST=redis
MODEL_STORAGE_DATABASE_PORT=6379
MODEL_STORAGE_DATABASE_NUMBER=0
LOGGING_LEVEL=INFO
```

## Interaction with Inferoxy

We will use REST API bridge to communicate with Inferoxy. So we need to define function `process` that will take an image in bytes format, make a packet and send it to Inferoxy, after that it will receive result and return number of people on the photo.
Let's make outline of interaction with Inferoxy

```python
import io

import numpy as np
from PIL import Image

from fastapi import FastAPI, File

app = FastAPI()


def read_image(image: bytes) -> np.ndarray:
    arr = np.array(Image.open(io.BytesIO(image)))
    return arr


def make_package(image_arr: np.ndarray) -> dict:
    return {}


async def process(package: dict) -> dict:
    return {"outputs": [{"output": {"faces": [1, 2, 3]}}]}


async def count_peoples(image: bytes) -> int:
    image_arr = read_image(image)
    json_package = make_package(image_arr)
    result = await process(json_package)
    peoples = len(result["outputs"][0]["output"]["faces"])
    return peoples


@app.post("/count")
async def count_peoples_route(image: bytes = File(...)):
    peoples_number = await count_peoples(image)
    return {"peoples": peoples_number}
```

Now let's write implementation of `make_package`:

```python
def make_package(image_arr: np.ndarray) -> dict:
    return {
        "model": "facedet-recognition",
        "source_id": str(uuid4()),
        "inputs": [
            {
                "shape": image_arr.shape,
                "datatype": "uint8",
                "data": image_arr.ravel().tolist(),
                "parameters": {},
            },
        ],
    }
```

and `process` function:

```python
async def process(package: dict) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "http://inferoxy:8698/infer", json=package, timeout=None
        )
    result = response.json()
    return result
```

## Result

You can find the whole application implemented [here](https://github.com/eora-ai/people_counter)
