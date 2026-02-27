| Front | Back | Theme |
| --- | --- | --- |
| local attention window | local receptive field / neighborhood attention | Attention Architectures & Context / Local & Sparse Windows |
| sliding-window attention | windowed attention / banded attention | Attention Architectures & Context / Local & Sparse Windows |
| dilated attention | strided attention | Attention Architectures & Context / Local & Sparse Windows |
| global tokens | global nodes / landmarks | Attention Architectures & Context / Local & Sparse Windows |
| top-k attention selection | keep-k / sparsify by top-k | Attention Architectures & Context / Local & Sparse Windows |
| introduce sparse attention patterns | sparsify attention / sparse connectivity | Attention Architectures & Context / Local & Sparse Windows |
| receptive field | context range | Attention Architectures & Context / Local & Sparse Windows |
| multi-query attention (MQA) | MQA / shared KV | Attention Architectures & Context / Query Sharing & Token Efficiency |
| grouped-query attention (GQA) | GQA | Attention Architectures & Context / Query Sharing & Token Efficiency |
| token pruning | token dropping / pruning | Attention Architectures & Context / Query Sharing & Token Efficiency |
| linearize the attention mechanism | linear attention / make attention linear | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| kernel feature map | random features / kernelization | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| feature map | mapping / projection | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| projection matrix | linear projection | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| rank-k approximation | truncated SVD / low-rank approx | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| low-rank approximation of attention | rank-reduced / low-dimensional approximation | Attention Architectures & Context / Linearization, Kernels & Low-Rank |
| combine global and local attention | hybrid attention / mixed attention | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| hybrid attention-SSM | mixed architecture | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| state space model (SSM) | SSM / sequence model | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| token mixing | interaction / mixing | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| attention pattern | connectivity pattern / sparsity pattern | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| attention drift | drift / instability | Attention Architectures & Context / Hybrid Architectures & State-Space Links |
| rotary embeddings | RoPE | Attention Architectures & Context / Positional Encoding & Context Range |
| absolute positional embeddings | absolute positions | Attention Architectures & Context / Positional Encoding & Context Range |
| context window | context length | Attention Architectures & Context / Positional Encoding & Context Range |
| length extrapolation | context extrapolation | Attention Architectures & Context / Positional Encoding & Context Range |
| block-wise attention computation | chunked attention / tiled attention | Attention Architectures & Context / Implementation Blocks & Masking |
| chunk-wise processing | block-wise / segmented | Attention Architectures & Context / Implementation Blocks & Masking |
| causal attention mask | triangular mask / autoregressive mask | Attention Architectures & Context / Implementation Blocks & Masking |
| attention mask | masking | Attention Architectures & Context / Implementation Blocks & Masking |
| speculative decoding | draft-and-verify | Serving & Inference Systems / Streaming & Speculative Pipelines |
| streaming attention | online attention | Serving & Inference Systems / Streaming & Speculative Pipelines |
| prefill phase | prompt processing stage | Serving & Inference Systems / Prefill / Decode Workflow |
| decode phase | generation stage | Serving & Inference Systems / Prefill / Decode Workflow |
| prefill bottleneck | prompt bottleneck | Serving & Inference Systems / Prefill / Decode Workflow |
| PagedAttention | cache paging / paged KV | Serving & Inference Systems / Serving Frameworks & Kernels |
| vLLM | vLLM engine | Serving & Inference Systems / Serving Frameworks & Kernels |
| TensorRT-LLM | TRT-LLM | Serving & Inference Systems / Serving Frameworks & Kernels |
| continuous batching | dynamic batching | Serving & Inference Systems / Serving Frameworks & Kernels |
| draft model | proposal model | Serving & Inference Systems / Draft-and-Verify Roles |
| verification model | target model | Serving & Inference Systems / Draft-and-Verify Roles |
| flash attention kernel | fused attention / IO-aware attention | Serving & Inference Systems / Latency, Memory & Cache Management |
| memory-efficient attention | efficient attention / low-memory attention | Serving & Inference Systems / Latency, Memory & Cache Management |
| reduce attention latency | speed up attention / lower latency | Serving & Inference Systems / Latency, Memory & Cache Management |
| KV cache eviction | cache eviction | Serving & Inference Systems / Latency, Memory & Cache Management |
| sequence parallelism | context parallelism | Distributed & Parallel Training / Parallelism Primitives |
| tensor parallelism | TP | Distributed & Parallel Training / Parallelism Primitives |
| pipeline parallelism | PP | Distributed & Parallel Training / Parallelism Primitives |
| data parallelism | DP | Distributed & Parallel Training / Parallelism Primitives |
| mixture-of-experts (MoE) layer | expert routing layer | Mixture-of-Experts & Capacity / Routing & Expert Topology |
| route tokens to experts | dispatch tokens / expert routing | Mixture-of-Experts & Capacity / Routing & Expert Topology |
| sparsely activated experts | sparse experts / conditional computation | Mixture-of-Experts & Capacity / Routing & Expert Topology |
| expert load balancing | load balance loss / auxiliary balancing | Mixture-of-Experts & Capacity / Balancing & Parallel Execution |
| expert parallelism | MoE parallelism | Mixture-of-Experts & Capacity / Balancing & Parallel Execution |
| increase model capacity without increasing compute | scale capacity cheaply / efficient scaling | Mixture-of-Experts & Capacity / Balancing & Parallel Execution |
| GLU-style activation | gated activation | Model Architecture & Normalization / Activations & Residual Handling |
| SwiGLU | gated linear units | Model Architecture & Normalization / Activations & Residual Handling |
| residual branch scaling | residual scaling | Model Architecture & Normalization / Activations & Residual Handling |
| residual connection | skip connection | Model Architecture & Normalization / Activations & Residual Handling |
| pre-norm architecture | Pre-LN / pre-layernorm | Model Architecture & Normalization / Normalization & Gradient Flow |
| post-norm architecture | Post-LN / post-layernorm | Model Architecture & Normalization / Normalization & Gradient Flow |
| improve gradient flow | ease optimization / improve backpropagation | Model Architecture & Normalization / Normalization & Gradient Flow |
| mitigate vanishing gradients | avoid gradient vanishing | Model Architecture & Normalization / Normalization & Gradient Flow |
| stabilize deep Transformers | make deep training stable | Model Architecture & Normalization / Normalization & Gradient Flow |
| RMSNorm instead of LayerNorm | RMS normalization | Model Architecture & Normalization / Normalization & Gradient Flow |
| normalize hidden states | apply normalization | Model Architecture & Normalization / Normalization & Gradient Flow |
| dropout rate | drop probability | Optimization & Regularization / Stochastic Regularizers |
| DropPath | stochastic depth | Optimization & Regularization / Stochastic Regularizers |
| stochastic depth | DropPath | Optimization & Regularization / Stochastic Regularizers |
| softmax saturation | saturation | Optimization & Regularization / Softmax Temperature & Diagnostics |
| temperature scaling | softmax temperature | Optimization & Regularization / Softmax Temperature & Diagnostics |
| attention sharpness | peakedness | Optimization & Regularization / Softmax Temperature & Diagnostics |
| loss spike | loss explosion | Optimization & Regularization / Softmax Temperature & Diagnostics |
| apply gradient clipping | clip gradients | Optimization & Regularization / Training Schedules & Constraints |
| learning rate warmup | warm-up schedule | Optimization & Regularization / Training Schedules & Constraints |
| cosine decay schedule | cosine annealing | Optimization & Regularization / Training Schedules & Constraints |
| weight decay | L2 regularization (approx.) | Optimization & Regularization / Training Schedules & Constraints |
| mixed precision training | FP16/BF16 training | Systems Efficiency & Precision / Precision & Memory Techniques |
| activation checkpointing | gradient checkpointing | Systems Efficiency & Precision / Precision & Memory Techniques |
| compute complexity | time complexity | Systems Efficiency & Precision / Resource & Performance Metrics |
| memory footprint | memory usage | Systems Efficiency & Precision / Resource & Performance Metrics |
| hardware efficiency | device efficiency | Systems Efficiency & Precision / Resource & Performance Metrics |
| throughput | speed / performance | Systems Efficiency & Precision / Resource & Performance Metrics |
| latency | response time | Systems Efficiency & Precision / Resource & Performance Metrics |
| depth scaling | deepen the network | Scaling, Evaluation & Theory / Scaling Strategies |
| width scaling | widen the network | Scaling, Evaluation & Theory / Scaling Strategies |
| scaling laws | power-law scaling | Scaling, Evaluation & Theory / Scaling Strategies |
| token pruning | token dropping / pruning | Scaling, Evaluation & Theory / Scaling Strategies |
| long-context benchmark | LongBench-style benchmarks | Scaling, Evaluation & Theory / Evaluation & Generalization |
| perplexity reduction | lower perplexity | Scaling, Evaluation & Theory / Evaluation & Generalization |
| inductive bias | prior / bias | Scaling, Evaluation & Theory / Evaluation & Generalization |
