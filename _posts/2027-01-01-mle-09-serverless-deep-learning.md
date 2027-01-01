---
layout: post
title: "Machine Learning Engineering - 09 - Serverless Deep Learning"
date: 2027-01-01 00:00:00-0000
math: true
categories: 
---

For this chapter, I will not take extensive notes because:
- I have been dealing with AWS Lambda and AWS API Gateway for years.
- I already had to deal with ONNX. See [this blog post](https://k-candidate.github.io/2026/11/13/onnx-wasm.html).

## 1. Why ONNX Replaces TF Lite for Serverless Deep Learning

* **The problem with TF Lite:** Newer versions of TensorFlow Lite are difficult to compile for Amazon Linux and have grown heavy, defeating the goal of lean serverless containers.
* **The problem with full frameworks:** Shipping full `torch` or `tensorflow` inside a Lambda container creates multi-gigabyte images, slow cold starts, and unnecessary training dependencies.
* **The ONNX solution:** Export the trained computation graph to `.onnx` and serve it with `onnxruntime` using `CPUExecutionProvider`.

## 2. Exporting Models to ONNX (Framework-Specific Pipelines)
* **PyTorch (1-step native export):** PyTorch tracks explicit tensor graphs, so it exports directly:
  ```python
  torch.onnx.export(
      model,
      dummy_input,
      "model.onnx",
      input_names=["input"],
      output_names=["output"],
  )
  ```
* **TensorFlow / Keras (2-step export via `tf2onnx`):**
  1. Export Keras model to TF SavedModel format:
     ```python
     model.export("model_savedmodel")
     ```
  2. Compile SavedModel to ONNX:
     ```bash
     python -m tf2onnx.convert \
         --saved-model model_savedmodel \
         --opset 13 \
         --output model.onnx
     ```
* **Tabular models (`skl2onnx` / `onnxmltools`):** Translate non-graph tree ensembles into ONNX `TreeEnsembleClassifier` nodes (pass `options={id(clf): {"zipmap": False}}` in `skl2onnx` to output flat float arrays instead of dictionaries).

## 3. Framework-Free Image Preprocessing & Tensor Layouts
* **No `torchvision` or `tf.keras` in production:** Replicate exact training preprocessing using lightweight `Pillow` + `numpy` (or `keras-image-helper` for standard Keras architectures like Xception).
* **Critical layout difference (`BHWC` vs. `BCHW`):**
  * **TensorFlow / Keras models** expect **`BHWC`** (`[Batch, Height, Width, Channels]`).
  * **PyTorch models** expect **`BCHW`** (`[Batch, Channels, Height, Width]`), requiring a channel transpose (`np.transpose(x, (2, 0, 1))`) plus ImageNet normalization (`mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`) and `np.float32` casting.

## 4. Running Inference with `onnxruntime` on AWS Lambda
* **Standard Lambda (CPU):** Default on-demand Lambda runs on x86_64/ARM64 CPUs. Install `onnxruntime` and set `providers=["CPUExecutionProvider"]`. Increasing Lambda Memory (RAM) proportionally scales vCPUs (up to 6 vCPUs at 10 GB RAM), accelerating multi-threaded CPU matrix math.
* **Note on GPU Lambda (Lambda Managed Instances):** AWS supports G-series GPU instances (`g5`, `g6`, etc.) for Lambda Event Functions via **Lambda Managed Instances (LMI)** by attaching a GPU Capacity Provider and `AcceleratorConfig`. This enables `onnxruntime-gpu` (`CUDAExecutionProvider`) or curated CUDA/vLLM images with per-environment concurrency for heavier models (e.g., LLMs, diffusion, heavy vision), while standard CPU Lambda remains simpler and cheaper for lightweight CNNs.
* **Global session initialization:** Initialize `ort.InferenceSession` outside `lambda_handler` so the model loads once during container `INIT` and stays warm across invocations:
  ```python
  import onnxruntime as ort

  session = ort.InferenceSession("model.onnx", providers=["CPUExecutionProvider"])
  input_name = session.get_inputs()[0].name
  output_name = session.get_outputs()[0].name

  def predict(X):
      # X must be a float32 NumPy array matching the expected batch/channel layout
      preds = session.run([output_name], {input_name: X})[0]
      return preds[0].tolist()
  ```
