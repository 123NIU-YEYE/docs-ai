sidebar_position: 9

# ModelZoo
>
> Model data in ModelZoo is updated regularly. For model application examples, refer to [ai-sdk
> ](https://github.com/spacemit-com/ai-sdk)

- [ModelZoo](#modelzoo)
  - [Base Models](#base-models)
    - [Benchmark Method](#benchmark-method)
    - [ResNet](#resnet)
    - [MobileNet](#mobilenet)
    - [EfficientNet](#efficientnet)
    - [ViT](#vit)
    - [YOLOv5](#yolov5)
    - [YOLOv6](#yolov6)
    - [YOLOv8](#yolov8)
    - [YOLOv8-Seg](#yolov8-seg)
    - [YOLOv8-Pose](#yolov8-pose)
    - [YOLOv12](#yolov12)
    - [Audio Models](#audio-models)
  - [Large Language Models](#large-language-models)
    - [K3](#k3)
      - [Benchmark Method](#benchmark-method-1)
      - [Qwen](#qwen)
      - [HunYuan](#hunyuan)
      - [Llama](#llama)
      - [Gemma](#gemma)
      - [MiniCPM](#minicpm)
    - [K1](#k1)
      - [Benchmark Method](#benchmark-method-2)
  - [Multimodal Large Models](#multimodal-large-models)
    - [Benchmark Method](#benchmark-method-3)
    - [VLM](#vlm)
    - [ASR](#asr)

## Base Models
- K1
> - Inference engine version: spacemit-ort-2.0.6
> - OS: bianbu-3.0
> - Date: 2026-7-27

- K3
> - Inference engine version: [v2.0.6](https://github.com/spacemit-com/onnxruntime/releases/download/2.0.6/spacemit-ort.riscv64.2.0.6.tar.gz)
> - OS: bianbu-4.0rc3
> - Date: 2026-7-27

### Benchmark Method
~~~
# Enter the spacemit-ort library path
# cd {spacemit_ort_lib}/
export LD_LIBRARY_PATH=./lib/

# Replace ${model_path} with your own model file path and ${num of cores} with the number of CPU cores to use
./bin/onnxruntime_perf_test ${model_path} -e spacemit -r 10 -x 1 -S 1 -s -c 1 -i "SPACEMIT_EP_INTRA_THREAD_NUM|${num of cores}" -I

# Example output:
using SpaceMITExecutionProvider
setting SPACEMIT_EP_INTRA_THREAD_NUM : 4
Setting intra_op_num_threads to 1
Session creation time cost: 0.169475 s
First inference time cost: 109 ms
Total inference time cost: 0.0727021 s
Total inference requests: 10
Average inference time cost total: 7.270205 ms
Total inference run time: 0.0727619 s
Number of inferences per second: 137.435
Avg CPU usage: 62 %
Peak working set size: 91336704 bytes
Avg CPU usage:62
Peak working set size:91336704
Runs:10
Min Latency: 0.00720383 s
Max Latency: 0.00730163 s
P50 Latency: 0.00727787 s
P90 Latency: 0.00730163 s
P95 Latency: 0.00730163 s
P99 Latency: 0.00730163 s
P999 Latency: 0.00730163 s

# "Average inference time cost total" indicates the single-frame inference latency.
~~~

### ResNet

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [resnet18](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet18.q.onnx) | int8 | 224x224 | 40.68 | 22.15 | 12.99 |
| [resnet50](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet50.q.onnx) | int8 | 224x224 | 95.36 | 52.89 | 32.29 |
| [resnet50](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet50.fp16.onnx) | fp16 | 224x224 | 674.48 | 348.92 | 213.96 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [resnet18](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet18.q.onnx) | int8 | 224x224 | 8.00 | 4.74 | 2.90 | 2.07 |
| [resnet50](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet50.q.onnx) | int8 | 224x224 | 21.00 | 12.21 | 7.72 | 5.47 |
| [resnet50.batch4](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet50.b4.q.onnx) | int8 | 224x224 | 77.99 | 42.75 | 24.62 | 15.38 |
| [resnet50](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/resnet/resnet50.fp16.onnx) | fp16 | 224x224 | 37.64 | 21.95 | 14.89 | 11.36 |

### MobileNet

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [mobilenet_v1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v1.q.onnx) | int8 | 224x224 | 28.99 | 15.17 | 9.14 |
| [mobilenet_v2](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v2.q.onnx) | int8 | 224x224 | 28.83 | 17.86 | 11.81 |
| [mobilenet_v3_small](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v3_small.fp16.onnx) | fp16 | 224x224 | 25.82 | 15.52 | 9.99 |
| [mobilenet_v3_large](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v3_large.fp16.onnx) | fp16 | 224x224 | 65.79 | 39.79 | 25.28 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- |---|
| [mobilenet_v1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v1.q.onnx) | int8 | 224x224 | 12.67 | 7.21 | 3.91 | 2.35 |
| [mobilenet_v2](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v2.q.onnx) | int8 | 224x224 | 17.69 | 9.92 | 5.22 | 3.26 |
| [mobilenet_v3_small](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v3_small.fp16.onnx) | fp16 | 224x224 | 8.71 | 5.14 | 3.23 | 2.75 |
| [mobilenet_v3_large](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/mobilenet/mobilenet_v3_large.fp16.onnx) | fp16 | 224x224 | 16.59 | 9.67 | 5.95 | 4.52 |

### EfficientNet

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [efficientnet_v1_b0](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b0.q.onnx) | int8 | 224x224 | 80.79 | 46.10 | 29.91 |
| [efficientnet_v1_b1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b1.q.onnx) | int8 | 224x224 | 115.95 | 66.09 | 42.71 |
| [efficientnet_v2_s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v2_s.q.onnx) | int8 | 224x224 | 162.11 | 91.75 | 57.08 |
| [efficientnet_v1_b0](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b0.fp16.onnx) | fp16 | 224x224 | 136.75 | 79.19 | 53.62 |
| [efficientnet_v1_b1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b1.fp16.onnx) | fp16 | 224x224 | 193.29 | 112.98 | 78.21 |
| [efficientnet_v2_s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v2_s.fp16.onnx) | fp16 | 224x224 | 597.90 | 323.13 | 185.05 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- |---|
| [efficientnet_v1_b0](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b0.q.onnx) | int8 | 224x224 | 40.84 | 22.51 | 12.89 | 9.85 |
| [efficientnet_v1_b1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b1.q.onnx) | int8 | 224x224 | 63.46 | 34.46 | 19.80 | 14.75 |
| [efficientnet_v2_s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v2_s.q.onnx) | int8 | 224x224 | 58.41 | 33.46 | 19.80 | 13.53 |
| [efficientnet_v1_b0](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b0.fp16.onnx) | fp16 | 224x224 | 43.35 | 23.67 | 14.30 | 10.91 |
| [efficientnet_v1_b1](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v1_b1.fp16.onnx) | fp16 | 224x224 | 63.37 | 35.19 | 20.96 | 15.63 |
| [efficientnet_v2_s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/efficientnet/efficientnet_v2_s.fp16.onnx) | fp16 | 224x224 | 82.89 | 47.68 | 29.77 | 20.67 |

### ViT

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [vit_b_16](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/vit/vit_b_16.q.onnx) | int8 | 224x224 | 506.60 | 328.01 | 167.38 |
| [vit_b_16](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/vit/vit_b_16.fp16.onnx) | fp16 | 224x224 | 2478.26 | 1398.33 | 765.65 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [vit_b_16](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/vit/vit_b_16.q.onnx) | int8 | 224x224 | 100.90 | 56.64 | 35.19 | 23.76 |
| [vit_b_16](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/vit/vit_b_16.fp16.onnx) | fp16 | 224x224 | 138.46 | 86.37 | 62.11 | 48.75 |

### YOLOv5

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [yolov5n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5n.q.onnx) | int8 | 640x640 | 242.92 | 132.91 | 79.59 |
| [yolov5s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5s.q.onnx) | int8 | 640x640 | 465.30 | 244.70 | 142.46 |
| [yolov5m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5m.q.onnx) | int8 | 640x640 | 959.66 | 493.48 | 273.47 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolov5n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5n.q.onnx) | int8 | 640x640 | 43.76 | 24.11 | 14.36 | 9.57 |
| [yolov5s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5s.q.onnx) | int8 | 640x640 | 73.40 | 40.20 | 23.95 | 15.81 |
| [yolov5m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov5/yolov5m.q.onnx) | int8 | 640x640 | 152.03 | 81.90 | 45.88 | 28.97 |

### YOLOv6

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [yolov6n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov6/yolov6n.q.onnx) | int8 | 640x640 | 173.42 | 93.21 | 55.98 |
| [yolov6s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov6/yolov6s.q.onnx) | int8 | 640x640 | 438.71 | 224.39 | 123.60 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolov6n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov6/yolov6n.q.onnx) | int8 | 640x640 | 31.90 | 18.04 | 10.95 | 7.53 |
| [yolov6s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov6/yolov6s.q.onnx) | int8 | 640x640 | 65.37 | 35.98 | 21.33 | 13.42 |

### YOLOv8
- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [yolov8n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8n.q.onnx) | int8 | 640x640 | 233.76 | 123.09 | 73.74 |
| [yolov8s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8s.q.onnx) | int8 | 640x640 | 515.20 | 273.62 | 150.33 |
| [yolov8m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8m.q.onnx) | int8 | 640x640 | 1050.21 | 529.48| 298.47 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolov8n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8n.q.onnx) | int8 | 640x640 | 41.41 | 23.08 | 13.85 | 9.51 |
| [yolov8s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8s.q.onnx) | int8 | 640x640 | 74.50 | 41.19 | 24.89 | 16.65 |
| [yolov8m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8/yolov8m.q.onnx) | int8 | 640x640 | 157.80 | 85.68 | 48.90 | 32.31 |

### YOLOv8-Seg

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolov8n-seg](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_seg/yolov8n-seg.q.onnx) | int8 | 640x640 | 61.59 | 33.57 | 19.40 | 12.75 |
| [yolov8s-seg](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_seg/yolov8s-seg.q.onnx) | int8 | 640x640 | 103.27 | 56.33 | 33.24 | 21.51 |
| [yolov8m-seg](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_seg/yolov8m-seg.q.onnx) | int8 | 640x640 | 204.94 | 109.94 | 61.93 | 39.61 |

### YOLOv8-Pose

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolov8n-pose](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_pose/yolov8n-pose.q.onnx) | int8 | 640x640 | 46.42 | 26.18 | 16.16 | 11.16 |
| [yolov8s-pose](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_pose/yolov8s-pose.q.onnx) | int8 | 640x640 | 81.61 | 45.33 | 27.87 | 18.64 |
| [yolov8m-pose](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolov8_pose/yolov8m-pose.q.onnx) | int8 | 640x640 | 165.60 | 90.30 | 51.75 | 33.84 |

### YOLO12

- K1

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms |
| --- | --- | --- | --- | --- | --- |
| [yolo12n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12n.q.onnx) | int8 | 640x640 | 365.20 | 194.36 | 118.23 |
| [yolo12s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12s.q.onnx) | int8 | 640x640 | 795.61 | 443.95 | 246.50 |
| [yolo12m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12m.q.onnx) | int8 | 640x640 | 1921.82 | 1004.42 | 581.78 |

- K3

| Model | Type | Shape | 1 Core/ms | 2 Core/ms | 4 Core/ms | 8 Core/ms |
| --- | --- | --- | --- | --- | --- | --- |
| [yolo12n](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12n.q.onnx) | int8 | 640x640 | 107.56 | 57.85 | 32.55 | 21.73 |
| [yolo12s](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12s.q.onnx) | int8 | 640x640 | 191.31 | 102.05 | 56.90 | 36.24 |
| [yolo12m](https://archive.spacemit.com/spacemit-ai/model_zoo/vision/yolo12/yolo12m.q.onnx) | int8 | 640x640 | 378.55 | 200.75 | 110.23 | 69.17 |

### Audio Models

- K1

| Model | Type | 4 Core/rtf |
| --- | --- | --- |
| melotts | dyn_int8  | 0.984 |
| [sensevoice](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/sensevoice.tar.gz) | dyn_int8 | --- |

- K3

| Model | Type | 4 Core/rtf | 8 Core/rtf |
| --- | --- | --- | --- |
| melotts | dyn_int8  | 0.530 | --- |
| [sensevoice](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/sensevoice.tar.gz) | dyn_int8 | 0.1124 | 0.1380 |

## Large Language Models

### K3

> - llama.cpp version: [0.2.6](https://github.com/spacemit-com/llama.cpp/releases/download/v0.2.6/spacemit-llama.cpp.riscv64.0.2.6.tar.gz) · [SpineRuntime](https://github.com/spacemit-com/spine-runtime)
> - OS: bianbu-4.0.8
> - Date: 2026-12-07

#### Benchmark Method

PP128 measures prefill throughput for 128 input tokens, and TG128 measures generation throughput for 128 tokens with an empty context. Short tests are timed 3 times after warmup, and the table reports the average.

For long tests, PP10240 measures prefill throughput for 10,240 input tokens. TG128 (10K context) only measures the time to generate 128 tokens after 10,240 tokens are already present. Long tests are timed once after warmup.

`-lm none` loads model weights into memory through regular file reads, disabling file memory mapping (`mmap`) and memory locking (`mlock`). Replace the paths in the examples with the actual installation directories and GGUF file path.

```bash
export LLAMA_CPP_DIR=/path/to/spacemit-llama.cpp.riscv64.0.2.6
export SPINE_RUNTIME_DIR=/path/to/spine-runtime
export MODEL_PATH=/path/to/model.gguf
export LD_LIBRARY_PATH="$LLAMA_CPP_DIR/lib:$SPINE_RUNTIME_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export GGML_SPACEMIT_BACKEND=1
export GGML_SPACEMIT_WORKERS=8
export SPACEMIT_PERFER_CORE_ID=8,9,10,11,12,13,14,15

# Short-context PP128 and TG128
"$LLAMA_CPP_DIR/bin/llama-bench" -m "$MODEL_PATH" --device SPACEMIT0 \
  -t 8 -b 2048 -ub 128 -fa on -ctk f16 -ctv f16 -lm none \
  -p 128 -n 128 -r 3 -o json

# Long-context PP10240
"$LLAMA_CPP_DIR/bin/llama-bench" -m "$MODEL_PATH" --device SPACEMIT0 \
  -t 8 -b 2048 -ub 2048 -fa on -ctk f16 -ctv f16 -lm none \
  -p 10240 -n 0 -r 1 -o json

# Long-context TG128 (10,240 tokens already present)
"$LLAMA_CPP_DIR/bin/llama-bench" -m "$MODEL_PATH" --device SPACEMIT0 \
  -t 8 -b 2048 -ub 2048 -fa on -ctk f16 -ctv f16 -lm none \
  -p 0 -n 128 -d 10240 -r 1 -o json
```

#### Qwen

| Model | Quantization | PP128 (token/s) | TG128 (token/s) | PP10240 (token/s) | TG128 (10K context, token/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| [Qwen3-0.6B](https://www.modelscope.cn/models/unsloth/Qwen3-0.6B-GGUF/file/view/master/Qwen3-0.6B-Q4_0.gguf?status=2) | Q4_0 | 1138.51 | 49.00 | ----- | ----- |
| [Qwen3-1.7B](https://www.modelscope.cn/models/unsloth/Qwen3-1.7B-GGUF/file/view/master/Qwen3-1.7B-Q4_0.gguf?status=2) | Q4_0 | 516.95 | 20.41 | ----- | ----- |
| [Qwen3-30B-A3B-Instruct-2507](https://www.modelscope.cn/models/unsloth/Qwen3-30B-A3B-Instruct-2507-GGUF/file/view/master/Qwen3-30B-A3B-Instruct-2507-Q4_0.gguf?status=2) | Q4_0 | 114.35 | 11.53 | 41.66 | 4.89 |
| [Qwen3.5-0.8B](https://www.modelscope.cn/models/unsloth/Qwen3.5-0.8B-GGUF/file/view/master/Qwen3.5-0.8B-Q4_0.gguf?status=2) | Q4_0 | 563.09 | 34.07 | ----- | ----- |
| [Qwen3.5-2B](https://www.modelscope.cn/models/unsloth/Qwen3.5-2B-GGUF/file/view/master/Qwen3.5-2B-Q4_0.gguf?status=2) | Q4_0 | 349.17 | 18.02 | 356.28 | 15.56 |
| [Qwen3.5-35B-A3B](https://huggingface.co/unsloth/Qwen3.5-35B-A3B-GGUF/blob/main/Qwen3.5-35B-A3B-UD-Q4_K_XL.gguf) | UD-Q4_K_XL | 63.08 | 8.21 | 68.44 | 7.29 |
| [Qwen3.6-35B-A3B](https://modelscope.cn/models/bartowski/Qwen_Qwen3.6-35B-A3B-GGUF/resolve/master/Qwen_Qwen3.6-35B-A3B-Q4_0.gguf?view=false) | Q4_0 | 96.93 | 10.35 | 116.24 | 8.84 |

#### HunYuan

| Model | Quantization | PP128 (token/s) | TG128 (token/s) |
| --- | --- | ---: | ---: |
| [HY-MT1.5-1.8B-XH](https://modelscope.cn/models/shoujiekeji/HY-MT1.5-1.8B-GGUF/resolve/d642e5aee877db6215d9e931791f5dc6cc8a5305/HY-MT1.5-1.8B-XH-Q4_K_M.gguf) | Q4_K_M | 369.76 | 18.43 |

#### Llama

| Model | Quantization | PP128 (token/s) | TG128 (token/s) |
| --- | --- | ---: | ---: |
| [Llama 2 7B](https://www.modelscope.cn/models/TheBloke/Llama-2-7B-GGUF/resolve/master/llama-2-7b.Q4_0.gguf) | Q4_0 | 154.16 | 5.92 |

#### Gemma

| Model | Quantization | PP128 (token/s) | TG128 (token/s) | PP10240 (token/s) | TG128 (10K context, token/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| [Gemma-4-E2B-it](https://huggingface.co/unsloth/gemma-4-E2B-it-GGUF/resolve/90f9618340396838ee7ff5b0ba2da27da62953d3/gemma-4-E2B-it-Q4_0.gguf) | Q4_0 | 242.47 | 15.48 | 247.24 | 13.56 |

#### MiniCPM

| Model | Quantization | PP128 (token/s) | TG128 (token/s) | PP10240 (token/s) | TG128 (10K context, token/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| [MiniCPM5-2B](https://huggingface.co/bartowski/MiniCPM5-2B-GGUF/resolve/31fee0334c4ed9f1e079afe586ba30cb83e0f883/MiniCPM5-2B-Q4_0.gguf) | Q4_0 | 357.78 | 15.65 | ----- | ----- |
| [MiniCPM5-15B-A2.5B](https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B-GGUF/resolve/master/MiniCPM5-15B-A2.5B-Q4_K_M.gguf) | Q4_K_M | 117.38 | 13.28 | 56.05 | 4.94 |

### K1

> - llama.cpp version: [0.2.6](https://github.com/spacemit-com/llama.cpp/releases/download/v0.2.6/spacemit-llama.cpp.riscv64.0.2.6.tar.gz) · [SpineRuntime](https://github.com/spacemit-com/spine-runtime)
> - OS: bianbu-2.2
> - Date: 2026-12-07

#### Benchmark Method

PP128 and TG128 are each timed 3 times after warmup, and the table reports the average. Replace the paths in the examples with the actual installation directories and GGUF file path.

```bash
export LLAMA_CPP_DIR=/path/to/spacemit-llama.cpp.riscv64.0.2.6
export SPINE_RUNTIME_DIR=/path/to/spine-runtime
export MODEL_PATH=/path/to/model.gguf
export LD_LIBRARY_PATH="$LLAMA_CPP_DIR/lib:$SPINE_RUNTIME_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export GGML_SPACEMIT_BACKEND=1
GGML_SPACEMIT_WORKERS=4 SPACEMIT_PERFER_CORE_ID=0,1,2,3 \
  "$LLAMA_CPP_DIR/bin/llama-bench" -m "$MODEL_PATH" --device SPACEMIT0 \
  -t 4 -b 2048 -ub 128 -fa on -ctk f16 -ctv f16 -lm none \
  -p 128 -n 128 -r 3 -o json
```

| Model | Quantization | PP128 (token/s) | TG128 (token/s) |
| --- | --- | ---: | ---: |
| [Qwen3-0.6B](https://www.modelscope.cn/models/unsloth/Qwen3-0.6B-GGUF/file/view/master/Qwen3-0.6B-Q4_0.gguf?status=2) | Q4_0 | 58.27 | 11.28 |
| [Qwen3-1.7B](https://www.modelscope.cn/models/unsloth/Qwen3-1.7B-GGUF/file/view/master/Qwen3-1.7B-Q4_0.gguf?status=2) | Q4_0 | 17.41 | 5.12 |
| [Qwen3.5-0.8B](https://www.modelscope.cn/models/unsloth/Qwen3.5-0.8B-GGUF/file/view/master/Qwen3.5-0.8B-Q4_0.gguf?status=2) | Q4_0 | 23.42 | 6.80 |
| [Qwen3.5-2B](https://www.modelscope.cn/models/unsloth/Qwen3.5-2B-GGUF/file/view/master/Qwen3.5-2B-Q4_0.gguf?status=2) | Q4_0 | 9.87 | 3.12 |
| [HY-MT1.5-1.8B-XH](https://modelscope.cn/models/shoujiekeji/HY-MT1.5-1.8B-GGUF/resolve/d642e5aee877db6215d9e931791f5dc6cc8a5305/HY-MT1.5-1.8B-XH-Q4_K_M.gguf) | Q4_K_M | 13.44 | 3.98 |
| [MiniCPM5-2B](https://huggingface.co/bartowski/MiniCPM5-2B-GGUF/resolve/31fee0334c4ed9f1e079afe586ba30cb83e0f883/MiniCPM5-2B-Q4_0.gguf) | Q4_0 | 10.95 | 3.83 |

## Multimodal Large Models

- K3
> - llama.cpp version: [0.2.6](https://github.com/spacemit-com/llama.cpp/releases/download/v0.2.6/spacemit-llama.cpp.riscv64.0.2.6.tar.gz) · [SpineRuntime](https://github.com/spacemit-com/spine-runtime)
> - Inference engine version: [SpacemiT ONNX Runtime 2.0.8](https://github.com/spacemit-com/onnxruntime/releases/download/2.0.8/spacemit-ort.riscv64.2.0.8.tar.gz)
> - OS: bianbu-4.0.1
> - Date: 2026-12-09

- K1
> - llama.cpp version: [0.2.6](https://github.com/spacemit-com/llama.cpp/releases/download/v0.2.6/spacemit-llama.cpp.riscv64.0.2.6.tar.gz) · [SpineRuntime](https://github.com/spacemit-com/spine-runtime)
> - Inference engine version: [SpacemiT ONNX Runtime 2.0.8](https://github.com/spacemit-com/onnxruntime/releases/download/2.0.8/spacemit-ort.riscv64.2.0.8.tar.gz)
> - OS: bianbu-2.2
> - Date: 2026-12-09

### Benchmark Method

The following example uses K3: set the actual installation directories, model directory, and GGUF file path. For K1, change `LLM_THREADS` to 4 and the core list to `0,1,2,3`.

```bash
export LLAMA_CPP_DIR=/path/to/spacemit-llama.cpp.riscv64.0.2.6
export ORT_DIR=/path/to/spacemit-ort.riscv64.2.0.8
export SPINE_RUNTIME_DIR=/path/to/spine-runtime
export LD_LIBRARY_PATH="$LLAMA_CPP_DIR/lib:$ORT_DIR/lib:$SPINE_RUNTIME_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

export GGML_SPACEMIT_BACKEND=1
export SPACEMIT_PERFER_CORE_ID=8,9,10,11,12,13,14,15
MODEL_DIR=/path/to/model
MODEL_GGUF="$MODEL_DIR/model.gguf"
LLM_THREADS=8
export GGML_SPACEMIT_WORKERS="$LLM_THREADS"

# Enable the following line only when testing Qwen3-VL-30B-A3B
# export SPACEMIT_EP_DENSE_ACCURACY_LEVEL=1

"$LLAMA_CPP_DIR/bin/llama-server" -m "$MODEL_GGUF" \
  --media-backend smt --smt-config-dir "$MODEL_DIR" --device SPACEMIT0 -ngl 99 \
  -t "$LLM_THREADS" -tb "$LLM_THREADS" -np 1 -c 4096 -b 2048 -ub 512 \
  -ctk f16 -ctv f16 -fa on -lm none --reasoning off --jinja \
  --warmup --cache-ram 0 --no-cache-prompt --host 127.0.0.1 --port 8080
```

### VLM

The duration in the table runs from when the preprocessed tensor enters the vision encoder until the image embedding is returned. Vision encoding uses SpacemiT EP, and each entry is the average of 3 runs after warmup. Qwen3-VL-30B-A3B is tested with the vision encoder loaded separately.

- K3 (LLM 8 cores)

| Model | Image Size | VisionEncoder 4 Core (ms) | VisionEncoder 8 Core (ms) |
| --- | --- | ---: | ---: |
| [fastvlm-0.5B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/fastvlm-mm-0.5b-q4_1.tar.gz) | 512 × 512 | 238.64 | 146.04 |
| [Qwen3-VL-30B-A3B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/qwen30ba3b-mm-q4_1.tar.gz) | 768 × 768 | 3665.92 | 2553.65 |
| [Qwen3.5-0.8B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/Qwen3.5-0.8B.tar.gz) | 384 × 384 | 217.81 | 160.28 |
| [Qwen3.5-2B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/Qwen3.5-2B.tar.gz) | 384 × 384 | 602.63 | 593.70 |
| [Qwen3.5-4B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/Qwen3.5-4B.tar.gz) | 384 × 384 | 603.96 | 581.64 |

- K1 (LLM 4 cores)

| Model | Image Size | VisionEncoder 4 Core (ms) |
| --- | --- | ---: |
| [fastvlm-0.5B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/fastvlm-mm-0.5b-q4_1.tar.gz) | 512 × 512 | 2623.96 |
| [Qwen3.5-0.8B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/Qwen3.5-0.8B.tar.gz) | 384 × 384 | 2045.49 |
| [Qwen3.5-2B](https://archive.spacemit.com/spacemit-ai/model_zoo/vlm/Qwen3.5-2B.tar.gz) | 384 × 384 | 6582.24 |

### ASR

Audio encoding for Qwen3-ASR and Fun-ASR Nano uses SpacemiT EP. Gemma4 ASR uses the default CPU EP.

- K3

| Model | Quantization | Thread Configuration | RTF |
| --- | --- | --- | ---: |
| [Qwen3-ASR 0.6B](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/qwen3-asr-0.6B-dynq-q40.tar.gz) | Q4_0 + INT8 dynamic-quantized ONNX | LLM 8 / AudioEncoder 4 | 0.152 |
| [Qwen3-ASR 1.7B](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/qwen3-asr-1.7B-dynq-q40.tar.gz) | Q4_0 + INT8 dynamic-quantized ONNX | LLM 8 / AudioEncoder 4 | 0.317 |
| [Fun-ASR Nano](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/fun-asr-nano-2512-qq-q4km.tar.gz) | Q4_K_M + INT8 dynamic-quantized ONNX | LLM 4 / AudioEncoder 4 | 0.183 |
| [Gemma4 ASR E2B](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/gemma4-asr-E2B-q40.tar.gz) | Q4_0 + INT8 dynamic-quantized ONNX | LLM 8 / ORT CPU (default) | 1.224 (transcription) / 1.194 (translation) |

- K1

| Model | Quantization | Thread Configuration | RTF |
| --- | --- | --- | ---: |
| [Qwen3-ASR 0.6B](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/qwen3-asr-0.6B-dynq-q40.tar.gz) | Q4_0 + INT8 dynamic-quantized ONNX | LLM 4 / AudioEncoder 4 | 1.050 |
| [Qwen3-ASR 1.7B](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/qwen3-asr-1.7B-dynq-q40.tar.gz) | Q4_0 + INT8 dynamic-quantized ONNX | LLM 4 / AudioEncoder 4 | 2.175 |
| [Fun-ASR Nano](https://archive.spacemit.com/spacemit-ai/model_zoo/asr/fun-asr-nano-2512-qq-q4km.tar.gz) | Q4_K_M + INT8 dynamic-quantized ONNX | LLM 4 / AudioEncoder 4 | 1.053 |

- Qwen3-ASR transcription uses two Chinese audio clips of 1.620 s and 14.158 s.
- Fun-ASR Nano transcription uses Chinese (14.158 s), English (7.176 s), and Japanese (7.224 s) audio.
- Gemma4 ASR transcription uses 14.158 s Chinese audio. Translation uses Japanese (7.224 s), Korean (4.644 s), and Cantonese (5.184 s) audio.
