1. [NVIDIA Triton](https://developer.nvidia.com/nvidia-triton-inference-server)
- You will be restricted to use one of the supported frameworks like PyTorch, TensorFlow, ONNX Runtime, etc. There's no way to build a model with an appropriate Data Science stack like "series of Neural Networks + LightGBM classifier"
- No multi-node support
2. [MLFlow](https://mlflow.org/)
- Difficult to rollout updates due to tight integration with MLFlow's models interface
- No multi-node support
3. [Apache AirFlow](https://airflow.apache.org/) / [Kubeflow](https://www.kubeflow.org/)
- Rich tools to build an end-to-end Machine Learning pipelines, but require Computer Vision Engineers to learn how to write and support DAG components in production: often, updates of the model lead to rewrite these components
- Best fits enterprise scenarios where ML pipelines are already stable and don't change too much over time
4. [KF Serving](https://github.com/kubeflow/kfserving)
- Same problem as with NVIDIA Triton: a Computer Vision Engineer is tied to split his ML pipeline by components (prediction, pre-processing, post-processing and explainability) and support them individually

In contrast to all of the mentioned ML pipelines deployment systems, Inferoxy is designed to completely encapsulate Computer Vision Engineer's environment from the inference backend: CV Engineer doesn't need to interact with the inference backend anymore, decreasing amount of human resources needed to support Computer Vision models in production. At the same time, Inferoxy allows to deploy models in the multi-GPU/multi-node setup efficiently batching input data across workers.