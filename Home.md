# Inferoxy documentation

## What is it?

Inferoxy is a service for quick deploying and using dockerized Computer Vision models. 
It's a core of EORA's Computer Vision platform [Vision Hub](https://www.visionhub.ru/) that runs on top of AWS EKS.

## Why use it?

You should use it if:
- You want to simplify deploying Computer Vision models with an appropriate Data Science stack to production: 
  everything you need is to build a Docker image 
  with your model including any pre- and post-processing steps and push it into an accessible registry
- You have only one machine or a cluster for inference (CPU/GPU)
- Automatic batching for multi-GPU/multi-node setup
- Model versioning

## Alternatives

There are several alternatives:
- Triton
- MLFlow
- Airflow / Kubeflow
- KF Serving

You can find the detailed comparison in [[Comparison]] section.

## Next
- [[Getting Started]]
- [[Detailed overview]]
- [[Advanced configuration]]
- [[Deploy on kubernetes]]
