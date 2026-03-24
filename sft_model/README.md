---
library_name: peft
license: other
base_model: qwen/Qwen2-1.5B
tags:
- base_model:adapter:qwen/Qwen2-1.5B
- llama-factory
- lora
- transformers
pipeline_tag: text-generation
model-index:
- name: agent
  results: []
---

<!-- This model card has been generated automatically according to the information the Trainer had access to. You
should probably proofread and complete it, then remove this comment. -->

# agent

This model is a fine-tuned version of [qwen/Qwen2-1.5B](https://huggingface.co/qwen/Qwen2-1.5B) on the glaive_toolcall_en, the glaive_toolcall_zh, the alpaca_gpt4_en and the alpaca_gpt4_zh datasets.
It achieves the following results on the evaluation set:
- Loss: 1.2264

## Model description

More information needed

## Intended uses & limitations

More information needed

## Training and evaluation data

More information needed

## Training procedure

### Training hyperparameters

The following hyperparameters were used during training:
- learning_rate: 0.0001
- train_batch_size: 1
- eval_batch_size: 1
- seed: 42
- gradient_accumulation_steps: 8
- total_train_batch_size: 8
- optimizer: Use OptimizerNames.ADAMW_TORCH with betas=(0.9,0.999) and epsilon=1e-08 and optimizer_args=No additional optimizer arguments
- lr_scheduler_type: cosine
- lr_scheduler_warmup_steps: 0.1
- num_epochs: 3.0

### Training results

| Training Loss | Epoch  | Step  | Validation Loss |
|:-------------:|:------:|:-----:|:---------------:|
| 1.3123        | 0.0854 | 1000  | 1.2786          |
| 1.3304        | 0.1707 | 2000  | 1.2611          |
| 1.2822        | 0.2561 | 3000  | 1.2518          |
| 1.3288        | 0.3414 | 4000  | 1.2463          |
| 1.3212        | 0.4268 | 5000  | 1.2412          |
| 1.2578        | 0.5121 | 6000  | 1.2377          |
| 1.3207        | 0.5975 | 7000  | 1.2353          |
| 1.2672        | 0.6828 | 8000  | 1.2329          |
| 1.2831        | 0.7682 | 9000  | 1.2302          |
| 1.2671        | 0.8535 | 10000 | 1.2305          |
| 1.2795        | 0.9389 | 11000 | 1.2280          |
| 1.2266        | 1.0242 | 12000 | 1.2294          |
| 1.2307        | 1.1095 | 13000 | 1.2308          |
| 1.2038        | 1.1949 | 14000 | 1.2303          |
| 1.2121        | 1.2802 | 15000 | 1.2285          |
| 1.2450        | 1.3656 | 16000 | 1.2250          |
| 1.2138        | 1.4509 | 17000 | 1.2245          |
| 1.2434        | 1.5363 | 18000 | 1.2232          |
| 1.2075        | 1.6216 | 19000 | 1.2223          |
| 1.2200        | 1.7070 | 20000 | 1.2208          |
| 1.2606        | 1.7923 | 21000 | 1.2176          |
| 1.1760        | 1.8777 | 22000 | 1.2185          |
| 1.2045        | 1.9630 | 23000 | 1.2159          |
| 1.1829        | 2.0483 | 24000 | 1.2233          |
| 1.1904        | 2.1337 | 25000 | 1.2261          |
| 1.1454        | 2.2190 | 26000 | 1.2260          |
| 1.1723        | 2.3044 | 27000 | 1.2274          |
| 1.1528        | 2.3897 | 28000 | 1.2270          |
| 1.1936        | 2.4751 | 29000 | 1.2263          |
| 1.1428        | 2.5604 | 30000 | 1.2265          |
| 1.1547        | 2.6458 | 31000 | 1.2270          |
| 1.1418        | 2.7311 | 32000 | 1.2262          |
| 1.1374        | 2.8165 | 33000 | 1.2264          |
| 1.1230        | 2.9018 | 34000 | 1.2264          |
| 1.1335        | 2.9872 | 35000 | 1.2268          |


### Framework versions

- PEFT 0.18.1
- Transformers 5.2.0
- Pytorch 2.6.0+cu124
- Datasets 4.0.0
- Tokenizers 0.22.2