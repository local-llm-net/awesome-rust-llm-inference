# Awesome Rust LLM Inference

A curated list of open source Rust crates and tools for running, serving and building on large language models locally.

Running a large language model means loading its weights, turning text into tokens, doing the tensor maths for each new token on a CPU or GPU, and turning the tokens back into text. Rust is increasingly used for each of these steps: there are full inference engines written in Rust, Rust bindings to C++ engines such as llama.cpp and PyTorch, Rust building blocks such as tokenizers and weight-file formats, and servers and desktop apps that put these together. This list collects the maintained, open projects in that space and groups them by the job they do, so that you can pick the right crate for a local or self-hosted LLM project.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Inference engines](#inference-engines)
- [Bindings to other engines](#bindings-to-other-engines)
- [Serving and gateways](#serving-and-gateways)
- [Building blocks](#building-blocks)
- [Applications and client libraries](#applications-and-client-libraries)
- [Related lists](#related-lists)

## Inference engines

- [Burn](https://github.com/tracel-ai/burn) - Deep learning framework and tensor library for Rust with several backends, used for training and inference.
- [Candle](https://github.com/huggingface/candle) - Minimalist machine learning framework for Rust from Hugging Face, with example implementations of many LLMs and support for quantized GGUF models.
- [Crane](https://github.com/lucasjinreal/Crane) - Inference engine in pure Rust, built on Candle, for language, vision-language, speech and OCR models.
- [Kalosm](https://github.com/floneum/kalosm) - Rust library for running local language, audio and image models, with structured generation.
- [Luminal](https://github.com/luminal-ai/luminal) - Inference compiler written in Rust that compiles model graphs into optimised code for each backend.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - LLM inference engine in Rust with quantization, multimodal models and an HTTP server.
- [rullur](https://github.com/local-llm-net/rullur) - Inference engine with a Rust host that breaks every model into inspectable micro-operations and runs them on pluggable hardware backends (maintained by the list authors).
- [rust-bert](https://github.com/guillaume-be/rust-bert) - Ready-to-use NLP pipelines and transformer models in Rust, built on tch-rs or ONNX Runtime.
- [tract](https://github.com/sonos/tract) - Self-contained ONNX and TensorFlow inference engine written in Rust.
- [unillm](https://github.com/local-llm-net/unillm) - Modular inference runtime that puts many model architectures behind one Rust trait and loads GGUF and SafeTensors weights (maintained by the list authors).

## Bindings to other engines

- [llama-cpp-rs](https://github.com/dialai-ca/llama-cpp-rs) - Rust bindings for llama.cpp, published as the `llama-cpp-2` crate.
- [mullama](https://github.com/local-llm-net/mullama) - Local LLM runtime in Rust built on llama.cpp, with an Ollama-style CLI and server and bindings for other languages (maintained by the list authors).
- [ort](https://github.com/pykeio/ort) - Rust bindings for ONNX Runtime for running ONNX models, including language models.
- [tch-rs](https://github.com/LaurentMazare/tch-rs) - Rust bindings for the C++ API of PyTorch.

## Serving and gateways

- [candle-vllm](https://github.com/EricLBuehler/candle-vllm) - Serving platform built on Candle with an OpenAI-compatible API server for local models.
- [Shimmy](https://github.com/Michael-A-Kuykendall/shimmy) - Local GGUF inference server and CLI with an OpenAI-compatible API.
- [simllm](https://github.com/goodput-dev/simllm) - Synthetic LLM provider in Rust that answers in the OpenAI, Anthropic and other providers' wire formats, for testing gateways and clients (maintained by the list authors' affiliates).
- [smid](https://github.com/skelf-labs/smid) - Research libraries that compile a known LLM deployment into an immutable bundle and serve it through an OpenAI-compatible runtime (maintained by Skelf Labs, an affiliate of the list authors).
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - Hugging Face server for text embedding, reranking and sequence classification models.
- [ultrallm](https://github.com/goodput-dev/ultrallm) - OpenAI-compatible LLM gateway in Rust with about 50 provider integrations, including local servers such as Ollama and vLLM (maintained by the list authors' affiliates).

## Building blocks

- [llguidance](https://github.com/guidance-ai/llguidance) - Rust library for constrained decoding that enforces grammars and JSON schemas on model output.
- [safetensors](https://github.com/safetensors/safetensors) - File format and Rust crate for storing and loading tensors safely and quickly.
- [tokenizers](https://github.com/huggingface/tokenizers) - Hugging Face tokenizers, implemented in Rust with bindings for other languages.

## Applications and client libraries

- [async-openai](https://github.com/64bit/async-openai) - Async Rust client for the OpenAI API, usable with OpenAI-compatible local servers through a custom base URL.
- [Clowd](https://github.com/local-llm-net/clowd) - CPU-first desktop assistant for local models built with Tauri and Rust; it has no release yet (maintained by the list authors).
- [llmprogram-rs](https://github.com/goodput-dev/llmprogram-rs) - Rust library for LLM programs defined in YAML, with schema-validated inputs and outputs and templated prompts (maintained by the list authors' affiliates).
- [ollama-rs](https://github.com/pepperoni21/ollama-rs) - Rust client library for the Ollama API.
- [Rig](https://github.com/0xPlaygrounds/rig) - Rust library for building LLM applications and agents across providers, including local ones.

## Related lists

- [Awesome llama.cpp Bindings](https://github.com/local-llm-net/awesome-llama-cpp-bindings) - Bindings that run llama.cpp in-process from other languages (maintained by the list authors).
- [Awesome Local LLM Servers](https://github.com/local-llm-net/awesome-local-llm-servers) - Local servers with OpenAI-, Anthropic- and Ollama-compatible APIs (maintained by the list authors).
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust) - General curated list of Rust code and resources.
- [Awesome Rust LLM](https://github.com/jondot/awesome-rust-llm) - Earlier list of Rust tools for working with LLMs (not updated since 2023).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by local-llm-net, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by goodput-dev, an organisation affiliated with the maintainers of this list. Both kinds are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
