## Requirements
There should be Docker 18+ version installed on you machine. Look at [here](https://docs.docker.com/install/) to find installation details

## The algorithm
1. Create folder and put your Python code and model artefacts inside it
2. Write script `model.py` with the function `predict_batch` implemented
3. Write Dockerfile
4. Test your model by adding example images and videos and running tests
5. Place your model description into Inferoxy's `models.yaml` config file and start Inferoxy

## 1. Create folder and put your Python code and model artefacts inside it
To simplify the demo, let's use our previously implemented example. Follow [the link](https://github.com/eora-ai/visionhub-cli), clone the repo and switch to the `example` folder: the model code and assets are already there.

## 2. Write script `model.py` with the function `predict_batch` implemented
The `model.py` file is an entrypoint of your Computer Vision algorithm, the name **must be** exactly this one. You can implement initialization like loading state_dict in any place of the file.
### `predict_batch`
This is the main method you need to implement. Its signature is the following:
```python
def predict_batch(
    samples: List[Dict[str, Union[np.ndarray, str]]], draw: bool = True
) -> List[Dict[str, Any]]
```
`samples` here represent batch of input data in the following format:
```
[
    {
        "image": np.ndarray (H, W, 3), dtype=np.uint8, channels order: RGB,
        [Optional] "sound": np.ndarray (N, 2) or (N, 1) - MoviePy audio chunk,
        [Optional] "meta": <any pickle serializable object>
    }
]
```
Here:
- `"image"` - input image or video frame
- `"sound"` - audio frame from the input video's audio stream. One audio frame corresponds to one video frame
- `"meta"` - additional parameters passed to the model
Input data as batch indicates that the recommended scenario in which the model operates is processing images by batches. You can put any algorithm inside your model, but try to process inputs in batches to fully utilize your GPU/CPU environment.

You can use the key `meta` to read additional parameters sent to the model or ignore it if no additional arguments are expected.

The method should return a list of dictionaries with the following keys:
```
[
    {
        [Optional] "image": np.ndarray (H, W, 3), dtype=np.uint8, channels: RGB,
        [Optional] "sound": np.ndarray (N, 2) or (N, 1) - MoviePy audio chunk,
        "prediction": <any JSON serializable object>
    }
]
```
- `"image"` - visualization result (look at example below). It's optional and should be returned if `draw=True` was passed, otherwise you shouldn't return the visualization result in order to decrease network latency. So it's recommended to implement both branches
- `"sound"` - you can change audio stream of the output video (in case of video processing) if you send sound frames using this key: one sound frame corresponds to one output video frame. It's recommended to use [moviepy](https://zulko.github.io/moviepy/) to work with audio
- `"prediction"` - JSON representation of the model's prediction

Predictions example:
```json
[
    {
        "bbox": [
            [543, 84],
            [690, 294]
        ],
        "confidence": 0.9990229606628418,
        "landmarks": [
            [580, 138],
            [647, 147],
            [596, 162],
            [571, 219],
            [617, 226]
        ]
    }
]
```
Drawing result:
![Drawing result](https://i.imgur.com/JoFfczG.jpeg)

### [Optional] `init`
If your model works with video and you expect to keep some user state, you should reset this state when new user arrives. Inferoxy handles the reset automatically, but you have to implement `init` method that will be called by Inferoxy. It has the following signature:
```python
def init(
    height: int, width: int, fps: int, length: int, audio_fps: Optional[int] = None
)
```
Here:
- `height`: height of input video frames
- `width`: width of input video frames
- `fps`: frames per second of the input video
- `length`: total number of frames to expect when the last batch for this user comes
- `audio_fps`: frames per second of the input video's audio stream

## 3. Write Dockerfile
Open Dockerfile and learn its content. This is an example of a Dockerfile that you will use for your models. It contains two stages for building the image. As a base stage we use base image from Vision Hub:
```Dockerfile
FROM public.registry.visionhub.ru/models/base:v5 AS base
```
This command **must be** always present in your Dockerfile: the base image contains the message broker for exchanging inputs and outputs between your model and Inferoxy's backend.
The second stage starts from the command:
```Dockerfile
FROM ubuntu:18.04
```
Here user portion of the environment setup starts. You can base on any image and install almost any requirements you need. For example, you can base on `nvidia/cuda:10.0-runtime-ubuntu18.04` and install system requirements from `apt-get`.

After environment setup you have to put one more necessarry block of a Dockerfile which starts from `BEGIN Vision Hub API` and ends with `END Vision Hub API`. This block is also **obligatory**, it's needed for starting the message broker.

## 4. Test your model by adding example images and videos and running tests
### Test examples
Add images and videos inside `test_data` folder: these are your test data files that should cover ideally all possible usage scenarios. The following formats are supported:
- *images*: .jpg, .JPG, .jpeg, .JPEG, .png, .PNG files. Directory: `test_data/images`
- *pickle objects*: .pkl, .pickle objects containing images and additional parameters in cases when the model uses `meta` parameter. Data type - dictionary with the following keys:
```
{
    "image": np.ndarray of shape (H, W, 3), dtype=np.uint8, channels order: RGB,
    "meta": <any pickle serializable object>
}
```
Directory: `test_data/images`
- **videos**: .mp4, .avi files. Directory: `test_data/videos`
### Building image and running tests
Build your image:
```bash
docker build -t stub .
```
Run tests
```bash
docker run --rm -e TEST_MODE=1 -e BATCH_SIZE=128 --gpus=all stub
```
In case of successful run you will see the following output:
```
INFO:tester:Setting up tester...
INFO:tester:Tester is ready.
INFO:tester:[IMAGE_MODE] Testing started.
INFO:tester:[1/3 sample]: /app/test_data/images/shapki.jpg
INFO:tester:prediction 1/1: {'height': 1280, 'width': 1920}
INFO:tester:[1/3 sample]: PASSED.
INFO:tester:[2/3 sample]: /app/test_data/images/example.pickle
INFO:tester:prediction 1/1: {'height': 900, 'width': 1280}
INFO:tester:[2/3 sample]: PASSED.
INFO:tester:[3/3 sample]: /app/test_data/images/surfing.jpg
INFO:tester:prediction 1/1: {'height': 900, 'width': 1280}
INFO:tester:[3/3 sample]: PASSED.
INFO:tester:====================
INFO:tester:[IMAGE_MODE] 3/3 sample. TEST PASSED.
INFO:tester:====================
INFO:tester:[VIDEO_MODE] Testing started.
INFO:tester:[1/1 video] /app/test_data/videos/1007660344-preview.mp4
INFO:tester:[1/3 batch]
INFO:tester:[2/3 batch]
INFO:tester:[3/3 batch]
INFO:tester:[1/1 video]: PASSED.
INFO:tester:====================
INFO:tester:[VIDEO_MODE] 1/1 video. TEST PASSED.
INFO:tester:====================
```
If you see **FAILED** in any of the sections `IMAGE_MODE` or `VIDEO_MODE`, pay attention on those images or videos which your model failed on and fix the errors. Repeat building the image and running the tests until success.

## 5. Place your model description into Inferoxy's `models.yaml` config file and start Inferoxy
As mentioned in [[Simple application using Inferoxy]] the next step is to put model's info into the `models.yaml` config. Let's define it:
```yaml
stub:
  address: stub
  batch_size: 32
  run_on_gpu: False
  stateless: True
```
Here:
- `stub` - unique name of the model
- **address** - Docker image tag
- **batch_size** - maximum batch size supported by the model
- **run_on_gpu** - whether to run the model on GPU or CPU
- **stateless** - whether the model keeps user state

Follow the steps in [[Getting Started]] to run Inferoxy with the new `models.yaml` configuration.
When it's ready, we can make inference with a simple application in Python:
```python
import requests
from uuid import uuid4
import numpy as np
from PIL import Image

def make_package(image_arr: np.ndarray) -> dict:
    return {
        "model": "stub",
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

url = "http://localhost:8698/infer"
headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}

with Image.open("assets/input1.jpg") as image:
    img = np.array(image)

package = make_package(img)
response = requests.post(url, json=package, headers=headers)
data = response.json()
print(data['outputs'][0]['output'])
```
```bash
>>> {'height': 720, 'width': 1280}
```
That's all, you model is now ready to operate in a production environment