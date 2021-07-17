Ports:
- listen_address default: 7787
- send_address default: 7788

ZMQ python API is working with ZMQ protocol and pickled objects.
The Receiver is working on mode `PULL` and the Sender is working with mode `ROUTER`.

Format of input objects:
```python
{
  "source_id": str, # id of set of requests
  "model": str, # model slug
  "inputs": [
    {
      "shape": Optional[List[int]], # Distination shape,  data.reshape(shape)
      "datatype": Optional[fp16|fp32|uint8|int8|bool], # data.astype(datatype)
      "data": Any, # Input data, usualy numpy array.
      "parameters": dict, # Arbitrary dictionary with 
    }
  ]
}
```


Format of output objects

```python
{
    "model": str, # model slug
    "source_id": str, # id of set of requests
    "outputs": [
        "shape": Optional[List[int]], # shape of output results
        "datatype": Optional[fp16|fp32|uint8|int8|bool], # datatype of output results
        "data": Any, # data, usualy numpy array
        "output": Optional[dict], # meta output in dict format
        "parameters": Optional[dict], # input parameters
        "error": Optional[str], # If error is not empty, output and parameters are None.
    ],
}
```