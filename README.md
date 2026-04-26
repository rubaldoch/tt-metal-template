# TT-Metal Project Template

Template for building TT-Metal host applications with CMake, organized by example.

## Clean repository layout

```
tt-metal-template/
├── CMakeLists.txt
├── examples/
│   └── element_wise_vector_add/
│       ├── host/
│       │   └── main.cpp
│       └── kernels/
│           ├── compute/
│           │   └── eltwise_add.cpp
│           └── dataflow/
│               ├── read_tiles.cpp
│               └── write_tile.cpp
├── build/        # local build output (ignored)
└── generated/    # TT-Metal runtime artifacts (ignored)
```

This structure keeps each example self-contained (host code + kernels together),
which scales better when you add more workloads.

## Prerequisites

1. Linux (Ubuntu 22.04/24.04 recommended)
2. `cmake >= 3.22`
3. A TT-Metal source checkout that has already been built
4. Matching compiler/toolchain with your TT-Metal build

## Build TT-Metal

Follow the official install docs:
https://github.com/tenstorrent/tt-metal/blob/main/INSTALLING.md

Minimum flow:

```bash
git clone https://github.com/tenstorrent/tt-metal.git --recurse-submodules
cd tt-metal
export TT_METAL_HOME=$(pwd)
./build_metal.sh
```

## Configure and build this template

From this repository root:

```bash
export TT_METAL_HOME=/absolute/path/to/tt-metal

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

Optional CMake override:

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DTT_METAL_BUILD_DIR=/path/to/tt-metal/build_or_build_Release
```

Output binary:

```text
build/element_wise_vector_add
```

## Run

Run from the repository root so kernel paths resolve correctly:

```bash
./build/element_wise_vector_add
```

Expected success indicator:

```text
Test Passed
```

## Add a new example

1. Create a new directory under `examples/<your_example>/`
2. Place host code in `examples/<your_example>/host/`
3. Place kernels in `examples/<your_example>/kernels/compute` and `.../dataflow`
4. Add a new `add_tt_executable(...)` entry in `CMakeLists.txt`
5. In host code, pass kernel paths relative to repo root, for example:

```cpp
CreateKernel(
    program,
    "examples/my_example/kernels/dataflow/read_tiles.cpp",
    core,
    DataMovementConfig{...}
);
```

TT-Metal JIT-compiles kernels at runtime; no separate kernel build step is needed.

## Troubleshooting

1. `TT_METAL_HOME is not set`
   Set `export TT_METAL_HOME=/path/to/tt-metal`
2. `libtt_metal.so` not found
   Pass `-DTT_METAL_BUILD_DIR=...` to CMake
3. Kernel file not found at runtime
   Run executable from repository root

## License

MIT. See `LICENSE`.
