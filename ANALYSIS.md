# llama.cpp Repository Analysis

## Project Overview

**llama.cpp** is a high-performance C/C++ implementation of LLM (Large Language Model) inference with minimal dependencies. Licensed under MIT, it enables state-of-the-art LLM inference with minimal setup across a wide range of hardware.

## Key Features

| Feature | Details |
|---------|---------|
| Supported Models | 140+ architectures (LLaMA, Mistral, Qwen, Deepseek, Gemma, etc.) |
| Quantization | 1.5-bit through 8-bit integer quantization |
| GPU Backends | CUDA (NVIDIA), HIP (AMD), Metal (Apple), Vulkan, WebGPU, and 12+ more |
| CPU Optimization | AVX/AVX2/AVX512 (x86), NEON (ARM), RVV (RISC-V) |
| License | MIT |

## Code Statistics

| Language | Files | Lines of Code | Percentage |
|----------|-------|---------------|------------|
| C/C++ | ~601 | ~494,000 | 91% |
| Python | ~96 | ~46,000 | 9% |
| **Total** | **~697** | **~540,000** | **100%** |

## Directory Structure

```
llama.cpp/
├── src/           # Core library (model loading, tokenization, sampling, KV cache)
│   └── models/    # 115 model-specific implementation files
├── ggml/          # Tensor computation engine + 12 hardware backends
│   └── src/       # ggml-cpu, ggml-cuda, ggml-metal, ggml-vulkan, etc.
├── include/       # Public API headers (llama.h, llama-cpp.h)
├── common/        # Shared utilities (CLI parsing, chat, JSON, downloads)
├── tools/         # 18 tools (server, cli, quantize, bench, etc.)
├── examples/      # 29 examples (Android, SwiftUI, speculative decoding, etc.)
├── tests/         # 44 test files
├── vendor/        # 5 header-only dependencies
├── docs/          # Build, backend, and model addition guides
└── scripts/       # Build/utility scripts
```

## Key Source Files

| File | Size | Purpose |
|------|------|---------|
| `src/llama-model.cpp` | 524KB / 9,203 lines | Model loading and management |
| `common/arg.cpp` | 171KB | CLI argument parsing |
| `common/chat.cpp` | 147KB | Chat conversation management |
| `src/llama-vocab.cpp` | 157KB / 3,968 lines | Tokenization and vocabulary |
| `src/llama-arch.cpp` | 130KB / 2,835 lines | 140+ model architecture definitions |
| `src/llama-sampler.cpp` | 129KB / 3,885 lines | Sampling algorithms |
| `include/llama.h` | 80KB | Main C API header |

## Build System

- **CMake-based** (minimum version 3.14)
- Default build type: Release
- Platform support: Windows (MSVC), Linux/macOS (GCC/Clang), iOS, WebAssembly (Emscripten)
- Optional backend activation (CUDA, Metal, Vulkan, etc.)

## External Dependencies (vendor/ - all header-only)

1. **cpp-httplib** - HTTP server library (for server tool)
2. **nlohmann/json** - JSON parsing
3. **stb-image** - Image decoding (for multimodal support)
4. **miniaudio** - Audio decoding
5. **subprocess.h** - Process launching

> The core library has **zero runtime external dependencies** - only the C++ standard library is required.

## Testing Infrastructure

- 44 test files covering backend operations, grammar parsing, Unicode, samplers, memory allocation
- CMake-based test build configuration
- Specialized grammar parser tests in `tests/peg-parser/`

## Summary

llama.cpp is a mature, production-grade LLM inference engine with clean architecture (ggml for tensors, src for llama core, common for utilities, tools for applications) and extensive hardware support. It serves as the core backend for many popular frontends including Ollama, LM Studio, and others.

---

*Analysis generated on 2026-02-27*
