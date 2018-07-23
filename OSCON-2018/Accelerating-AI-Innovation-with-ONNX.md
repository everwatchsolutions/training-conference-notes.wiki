# Accelerating AI Innovation with ONNX and Open Source Tools

Sarah Bird - Facebook

PyTorch 1.0

There isn't one AI system/framework that works for everyone. 

Unframework - components that you can use building blocks to get what you need.  

## ONNX
 
Vision is to support seamless Interoperability. 
Enables models to be trained in one framework and transferred to another. 

Provide a standard way to represent models so that:

 - Serialized models are interoperatble between frameworks
 - Have a common target for optimization for different backends

ONNX v1:

-  Stable for Vision Apps
-  Beta for NLP

ONNX Model Zoo

- Collection of popular models. 
- Continous testing against frameworks and backends. 
- Target for optimizations
- useful as Pre-Trained Model Collection

Where have they used ONNX? 

- Oculus Tracking / lip tracking
- OCR
- Machine Translation (language translation used on facebook. 6B+ requests a day)

## Research to Production

- Step 1) research a model
- Step 2) scaling to facebook scale
- Step 3) Pushing to mobile (on device use, not in cloud)

Toolkits

Declarative Toolkits

- Static model
- easy to optimize
- confusing programming model

Imperative Toolkits

- Easy to code
- hard to optimize

PyTorch tries to bridge the two

There is an eco system for pytorch for things like Speech, Vision, Reasoning, etc.  


