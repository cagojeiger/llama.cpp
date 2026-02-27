# llama.cpp 컴포넌트 구조 분석 (초보자용)

> 이 문서는 llama.cpp 프로젝트의 전체 구조를 초보자가 이해할 수 있도록 정리한 것입니다.

## 프로젝트 개요

**llama.cpp**는 C/C++로 작성된 LLM(Large Language Model) 추론 엔진입니다.
외부 의존성 없이 다양한 하드웨어에서 AI 모델을 실행할 수 있게 해줍니다.

---

## 전체 디렉토리 구조 (최상위)

```
llama.cpp/
├── include/          # 공개 API 헤더 파일
├── src/              # 핵심 라이브러리 소스코드 (libllama)
├── ggml/             # 텐서 연산 백엔드 엔진
├── common/           # 도구/예제에서 공통으로 쓰는 유틸리티
├── tools/            # 주요 실행 도구들 (서버, CLI 등)
├── examples/         # 학습/참고용 예제 프로그램
├── tests/            # 단위/통합 테스트
├── scripts/          # 빌드/배포/벤치마크 스크립트
├── ci/               # CI/CD 파이프라인 설정
├── docs/             # 문서
├── grammars/         # GBNF 문법 파일 (출력 형식 제어)
├── gguf-py/          # GGUF 포맷 Python 라이브러리
├── models/           # 모델 저장 디렉토리
├── vendor/           # 외부 의존성
├── benches/          # 벤치마크
├── pocs/             # 실험적 개념증명 코드
├── licenses/         # 라이선스 파일
├── media/            # 미디어 파일 (이미지 등)
├── requirements/     # Python 의존성 목록
├── convert_*.py      # 모델 변환 스크립트 (Python)
├── CMakeLists.txt    # CMake 빌드 설정 (메인)
├── Makefile          # Make 빌드 설정
└── README.md         # 프로젝트 소개
```

---

## 1. `include/` — 공개 API 헤더

llama.cpp 라이브러리를 외부에서 사용할 때 포함하는 헤더 파일입니다.

| 파일 | 설명 |
|------|------|
| `llama.h` | **핵심 C API** — 모델 로딩, 토큰화, 추론 등 모든 주요 기능 |
| `llama-cpp.h` | C++ 래퍼 (스마트 포인터 등 C++ 편의 기능) |

> **초보자 팁**: `llama.h`가 이 프로젝트의 "정문"입니다. 여기서 제공하는 함수들이 외부 프로그램이 llama.cpp를 사용하는 인터페이스입니다.

---

## 2. `src/` — 핵심 라이브러리 (libllama)

`include/llama.h`에 선언된 API의 **실제 구현체**입니다. 각 파일이 명확한 역할을 담당합니다.

### 모델 관련
| 파일 | 역할 |
|------|------|
| `llama-model.cpp/h` | 모델 구조체 정의, 모델 로딩/관리 |
| `llama-model-loader.cpp/h` | GGUF 파일에서 모델 데이터를 읽어오는 로더 |
| `llama-model-saver.cpp/h` | 모델을 GGUF 파일로 저장하는 세이버 |
| `llama-arch.cpp/h` | 모델 아키텍처 정의 (LLaMA, GPT, Mistral 등) |
| `llama-hparams.cpp/h` | 하이퍼파라미터 (레이어 수, 임베딩 크기 등) |

### 추론(Inference) 관련
| 파일 | 역할 |
|------|------|
| `llama-context.cpp/h` | 추론 컨텍스트 — 실행 상태 관리 |
| `llama-batch.cpp/h` | 배치 처리 — 여러 토큰을 한번에 처리 |
| `llama-graph.cpp/h` | 연산 그래프 구성 (텐서 연산 순서 정의) |
| `llama-cparams.cpp/h` | 컨텍스트 파라미터 설정 |

### 메모리/KV 캐시
| 파일 | 역할 |
|------|------|
| `llama-kv-cache.cpp/h` | KV(Key-Value) 캐시 — 이전 토큰 정보 저장 |
| `llama-kv-cache-iswa.cpp/h` | ISWA(Sliding Window Attention) KV 캐시 |
| `llama-kv-cells.h` | KV 캐시 셀 관리 |
| `llama-memory.cpp/h` | 메모리 관리 기본 인터페이스 |
| `llama-memory-hybrid.cpp/h` | 하이브리드 메모리 관리 |
| `llama-memory-hybrid-iswa.cpp/h` | 하이브리드 + ISWA 메모리 |
| `llama-memory-recurrent.cpp/h` | 순환(Recurrent) 모델용 메모리 관리 |
| `llama-mmap.cpp/h` | 메모리 맵핑 (대용량 파일 효율적 로딩) |

### 토큰화/텍스트 처리
| 파일 | 역할 |
|------|------|
| `llama-vocab.cpp/h` | 어휘(Vocabulary) 관리 — 텍스트↔토큰 변환 |
| `llama-chat.cpp/h` | 채팅 템플릿 처리 (ChatML, Llama 등) |
| `unicode.cpp/h` | 유니코드 처리 |
| `unicode-data.cpp/h` | 유니코드 데이터 테이블 |

### 샘플링/문법
| 파일 | 역할 |
|------|------|
| `llama-sampler.cpp/h` | 샘플러 — 다음 토큰 선택 (temperature, top-k 등) |
| `llama-grammar.cpp/h` | 문법 기반 출력 제어 (JSON 등 형식 강제) |

### 양자화/기타
| 파일 | 역할 |
|------|------|
| `llama-quant.cpp/h` | 모델 양자화 (모델 크기 축소) |
| `llama-adapter.cpp/h` | LoRA 어댑터 지원 |
| `llama-io.cpp/h` | I/O 유틸리티 |
| `llama-impl.cpp/h` | 내부 구현 헬퍼 |
| `llama.cpp` | 메인 진입점, API 함수 구현 통합 |

---

## 3. `ggml/` — 텐서 연산 백엔드 엔진

**ggml**은 llama.cpp의 "두뇌"입니다. 실제 수학 연산(행렬 곱셈, 어텐션 등)을 수행하는 저수준 텐서 라이브러리입니다.

### 구조
```
ggml/
├── include/          # ggml 공개 헤더
│   ├── ggml.h        # 핵심 텐서 연산 API
│   ├── ggml-backend.h # 백엔드 추상화 레이어
│   ├── ggml-alloc.h  # 텐서 메모리 할당
│   ├── ggml-opt.h    # 최적화 (학습용)
│   ├── gguf.h        # GGUF 파일 포맷
│   ├── ggml-cpu.h    # CPU 백엔드
│   ├── ggml-cuda.h   # NVIDIA GPU (CUDA)
│   ├── ggml-metal.h  # Apple GPU (Metal)
│   ├── ggml-vulkan.h # Vulkan GPU
│   ├── ggml-sycl.h   # Intel GPU (SYCL)
│   ├── ggml-opencl.h # OpenCL GPU
│   ├── ggml-rpc.h    # 원격 프로시저 호출
│   └── ...기타 백엔드 헤더
│
└── src/              # 실제 구현
    ├── ggml.c / ggml.cpp   # 핵심 텐서 연산 구현
    ├── ggml-backend.cpp     # 백엔드 관리자
    ├── ggml-alloc.c         # 메모리 할당기
    ├── ggml-quants.c        # 양자화 커널
    ├── gguf.cpp             # GGUF 파일 읽기/쓰기
    ├── ggml-cpu/            # CPU 연산 (SIMD 최적화)
    ├── ggml-cuda/           # NVIDIA GPU 커널 (CUDA)
    ├── ggml-metal/          # Apple Metal 셰이더
    ├── ggml-vulkan/         # Vulkan 셰이더
    ├── ggml-sycl/           # Intel SYCL 백엔드
    ├── ggml-hip/            # AMD GPU (HIP/ROCm)
    ├── ggml-opencl/         # OpenCL 백엔드
    ├── ggml-rpc/            # 네트워크 원격 백엔드
    ├── ggml-blas/           # BLAS 라이브러리 연동
    ├── ggml-cann/           # Huawei Ascend NPU
    ├── ggml-musa/           # Moore Threads GPU
    ├── ggml-hexagon/        # Qualcomm Hexagon DSP
    ├── ggml-webgpu/         # WebGPU (브라우저)
    ├── ggml-virtgpu/        # 가상 GPU
    ├── ggml-zdnn/           # IBM z/OS 가속기
    └── ggml-zendnn/         # AMD ZenDNN
```

> **초보자 팁**: ggml은 "어떤 하드웨어에서 돌릴지"를 결정합니다. CPU만 있으면 `ggml-cpu`, NVIDIA GPU가 있으면 `ggml-cuda`가 사용됩니다.

---

## 4. `common/` — 공통 유틸리티 라이브러리

`tools/`와 `examples/`에서 공유하는 코드입니다. 직접적인 핵심 라이브러리는 아니지만, 모든 도구가 의존하는 중요한 계층입니다.

| 주요 파일 | 역할 |
|-----------|------|
| `common.cpp/h` | 범용 유틸리티 (파일 읽기, 시간 측정 등) |
| `arg.cpp/h` | 명령줄 인자 파싱 |
| `sampling.cpp/h` | 고수준 샘플링 전략 |
| `chat.cpp/h` | 채팅 기능 유틸리티 |
| `chat-parser*.cpp/h` | 채팅 응답 파싱 (XML 도구호출 등) |
| `json-schema-to-grammar.cpp/h` | JSON 스키마 → GBNF 문법 변환 |
| `json-partial.cpp/h` | 부분 JSON 파싱 |
| `download.cpp/h` | 모델 다운로드 기능 |
| `log.cpp/h` | 로깅 시스템 |
| `console.cpp/h` | 터미널 콘솔 제어 |
| `speculative.cpp/h` | 추측적 디코딩 (속도 향상 기법) |
| `ngram-*.cpp/h` | N-gram 캐시 (추측적 디코딩용) |
| `jinja/` | Jinja2 템플릿 엔진 (채팅 템플릿용) |

---

## 5. `tools/` — 주요 실행 도구 (사용자가 직접 사용)

이것들이 사용자가 실제로 실행하는 **프로그램**입니다.

| 도구 | 설명 | 빌드 결과물 |
|------|------|-------------|
| `cli/` | **대화형 CLI** — 터미널에서 모델과 대화 | `llama-cli` |
| `server/` | **HTTP API 서버** — OpenAI 호환 REST API 제공 | `llama-server` |
| `quantize/` | **양자화 도구** — 모델 크기 축소 (FP16→Q4 등) | `llama-quantize` |
| `llama-bench/` | **벤치마크** — 성능 측정 | `llama-bench` |
| `perplexity/` | **Perplexity 측정** — 모델 품질 평가 | `llama-perplexity` |
| `imatrix/` | **Importance Matrix** — 양자화 품질 개선용 | `llama-imatrix` |
| `gguf-split/` | **GGUF 분할/병합** — 대용량 모델 파일 분리 | `llama-gguf-split` |
| `export-lora/` | **LoRA 내보내기** — LoRA 어댑터 병합 | `llama-export-lora` |
| `tokenize/` | **토크나이저** — 텍스트↔토큰 변환 테스트 | `llama-tokenize` |
| `completion/` | **텍스트 완성** — 간단한 텍스트 생성 | `llama-completion` |
| `cvector-generator/` | **제어 벡터 생성** — 모델 행동 제어 | `llama-cvector-generator` |
| `mtmd/` | **멀티모달** — 이미지+텍스트 처리 | (라이브러리) |
| `tts/` | **TTS** — 텍스트 음성 변환 | `llama-tts` |
| `rpc/` | **RPC 서버** — 원격 GPU 연산 | `llama-rpc-server` |
| `batched-bench/` | **배치 벤치마크** — 배치 처리 성능 측정 | `llama-batched-bench` |
| `fit-params/` | **파라미터 피팅** — 모델 파라미터 조정 | `llama-fit-params` |

> **초보자 팁**: 가장 많이 쓰는 것은 `llama-cli` (터미널 대화)와 `llama-server` (API 서버)입니다.

---

## 6. `examples/` — 예제 프로그램

학습용 코드와 참고 구현입니다.

| 주요 예제 | 설명 |
|-----------|------|
| `simple/` | 가장 간단한 추론 예제 |
| `simple-chat/` | 간단한 채팅 예제 |
| `embedding/` | 텍스트 임베딩 생성 |
| `batched/` | 배치 처리 예제 |
| `parallel/` | 병렬 처리 예제 |
| `speculative/` | 추측적 디코딩 예제 |
| `lookahead/` | Lookahead 디코딩 예제 |
| `retrieval/` | RAG(검색 증강 생성) 예제 |
| `training/` | 학습(파인튜닝) 예제 |
| `diffusion/` | 디퓨전 모델 예제 |
| `save-load-state/` | 상태 저장/복원 예제 |
| `gguf/` | GGUF 파일 검사 도구 |
| `llama.android/` | Android 앱 예제 |
| `llama.swiftui/` | iOS/macOS SwiftUI 앱 예제 |

---

## 7. `tests/` — 테스트

프로젝트 품질을 보장하는 테스트 코드입니다.

| 테스트 영역 | 파일 |
|-------------|------|
| 백엔드 연산 | `test-backend-ops.cpp` |
| 문법 | `test-grammar-*.cpp` |
| 토크나이저 | `test-tokenizer-*.cpp` |
| 샘플링 | `test-sampling.cpp` |
| 양자화 | `test-quantize-*.cpp` |
| 채팅 | `test-chat-*.cpp` |
| JSON 스키마 | `test-json-schema-to-grammar.cpp` |
| GGUF 포맷 | `test-gguf.cpp` |
| 로그 | `test-log.cpp` |
| 스레드 안전 | `test-thread-safety.cpp` |

---

## 8. Python 컴포넌트

### 모델 변환 스크립트 (최상위)
| 파일 | 역할 |
|------|------|
| `convert_hf_to_gguf.py` | **HuggingFace → GGUF** 변환 (가장 많이 사용) |
| `convert_hf_to_gguf_update.py` | 변환 스크립트 업데이트 도구 |
| `convert_lora_to_gguf.py` | LoRA 어댑터 → GGUF 변환 |
| `convert_llama_ggml_to_gguf.py` | 구형 GGML → GGUF 변환 |

### `gguf-py/` — GGUF Python 라이브러리
GGUF 파일 포맷을 Python에서 읽고 쓰는 라이브러리입니다.
`pip install gguf`로 설치 가능합니다.

---

## 9. `grammars/` — GBNF 문법 파일

모델 출력을 특정 형식으로 제한하는 문법 파일입니다.

| 파일 | 용도 |
|------|------|
| `json.gbnf` | JSON 형식 출력 강제 |
| `json_arr.gbnf` | JSON 배열 형식 |
| `list.gbnf` | 리스트 형식 |
| `arithmetic.gbnf` | 수학 표현식 |
| `c.gbnf` | C 언어 코드 |
| `chess.gbnf` | 체스 기보 |
| `english.gbnf` | 영어 문장 |
| `japanese.gbnf` | 일본어 문장 |

---

## 10. 빌드 시스템

| 파일 | 용도 |
|------|------|
| `CMakeLists.txt` | **메인 CMake 빌드** (권장) |
| `Makefile` | Make 빌드 (간편하지만 일부 기능 제한) |
| `CMakePresets.json` | CMake 프리셋 설정 |
| `cmake/` | CMake 모듈/헬퍼 |
| `flake.nix` | Nix 빌드 설정 |

---

## 컴포넌트 관계도 (데이터 흐름)

```
사용자
  │
  ▼
┌─────────────────────────────────────┐
│  tools/ (CLI, Server, Quantize...) │  ← 사용자가 실행하는 프로그램
└──────────────┬──────────────────────┘
               │ 사용
               ▼
┌─────────────────────────────────────┐
│  common/ (유틸리티, 샘플링, 채팅)    │  ← 공통 기능 라이브러리
└──────────────┬──────────────────────┘
               │ 사용
               ▼
┌─────────────────────────────────────┐
│  src/ (libllama — 핵심 라이브러리)   │  ← 모델 로딩, 토큰화, 추론 관리
│  include/llama.h (공개 API)         │
└──────────────┬──────────────────────┘
               │ 호출
               ▼
┌─────────────────────────────────────┐
│  ggml/ (텐서 연산 엔진)              │  ← 실제 수학 연산 수행
│  ┌──────┬──────┬───────┬─────────┐  │
│  │ CPU  │ CUDA │ Metal │ Vulkan  │  │  ← 하드웨어별 백엔드
│  └──────┴──────┴───────┴─────────┘  │
└─────────────────────────────────────┘
```

## 핵심 요약

| 계층 | 컴포넌트 | 역할 |
|------|----------|------|
| **최상위** | `tools/`, `examples/` | 사용자가 실행하는 프로그램 |
| **중간** | `common/` | 도구들의 공통 기능 |
| **핵심** | `src/` + `include/` | 모델 관리, 토큰화, 추론 제어 |
| **기반** | `ggml/` | 텐서 수학 연산 + 하드웨어 추상화 |
| **보조** | `tests/`, `scripts/`, `grammars/` | 테스트, 스크립트, 문법 |
| **Python** | `convert_*.py`, `gguf-py/` | 모델 변환, GGUF 포맷 도구 |
