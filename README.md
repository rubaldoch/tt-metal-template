# TT-Metal External Project Template

A clean CMake template for building C++ applications that use
[TT-Metalium](https://github.com/tenstorrent/tt-metal) as an external library.

The template ships with a working **element-wise vector-add** example
(reader + compute + writer kernels) so you can verify the build immediately.

## Repository layout

```
tt-metal-template/
├── CMakeLists.txt            ← root build file (configure here)
├── kernels/
│   ├── dataflow/
│   │   ├── reader_tiles.cpp
│   │   └── writer_tile.cpp
│   └── compute/
│       └── eltwise_add.cpp
└── src/
    └── main.cpp              ← host driver (replace with your own)
```

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Ubuntu 22.04 / 24.04 | Only Linux is supported |
| `clang++-17` | Must match the compiler used to build tt-metal |
| `cmake >= 3.19` | |
| `ninja` | Optional but recommended |
| tt-metal (built from source) | See below |


## Step 1 — Build TT-Metal from source

Follow the [official instructions](https://github.com/tenstorrent/tt-metal/blob/main/INSTALLING.md).
A minimal summary:

```bash
git clone https://github.com/tenstorrent/tt-metal.git --recurse-submodules
cd tt-metal

export TT_METAL_HOME=$(pwd)
./build_metal.sh
```

After a successful build the shared library lives at:

```
$TT_METAL_HOME/build/tt_metal/libtt_metal.so
```

## Step 2 — Clone this template

```bash
git clone https://github.com/rubaldoch/tt-metal-template.git
cd tt-metal-template
```

## Step 3 — Configure

The following environment variables **must** be set (same as for tt-metal):

```bash
export TT_METAL_HOME=/path/to/tt-metal   # absolute path
```

Then run CMake, specifying the same compiler that was used to build tt-metal:

```bash
cmake -S . -B build \
      -DCMAKE_BUILD_TYPE=Release
```

### Optional CMake variables

| Variable | Default | Description |
|---|---|---|
| `TT_METAL_BUILD_DIR` | `$TT_METAL_HOME/build` | Path to the tt-metal build output |

If your tt-metal build lives in a non-default location (e.g. the older
`build_Release/` convention) pass it explicitly:

```bash
cmake -S . -B build \
      -DTT_METAL_BUILD_DIR=/path/to/tt-metal/build_Release
```

## Step 4 — Build

```bash
cmake --build build -j$(nproc)
# or with ninja:
cmake -S . -B build -G Ninja ...
ninja -C build
```

The binary is placed at `build/element_wise_vector_add`.

## Step 5 — Run

> **Important:** you must run the executable from the **repository root**.
> TT-Metal locates device kernels by resolving paths relative to the working
> directory. Running from a subdirectory will cause a "kernel not found" error.

```bash
# From the repository root:
./build/element_wise_vector_add
```

Expected output:

```
...
2026-04-26 15:05:32.932 | info     |           Metal | DPRINT enabled on device 0, worker core (x=0,y=0) (virtual (x=18,y=18)). (dprint_server.cpp:877)
2026-04-26 15:05:32.932 | info     |           Metal | DPRINT Server attached device 0 (dprint_server.cpp:917)
Test Passed
2026-04-26 15:05:33.588 | info     |           Metal | DPRINT Server detached device 0 (dprint_server.cpp:985)
2026-04-26 15:05:33.620 | info     |          Device | Closing user mode device drivers (tt_cluster.cpp:478)
2026-04-26 15:05:33.620 | info     |             UMD | Closing devices in cluster (cluster.cpp:961)
2026-04-26 15:05:33.620 | info     | EmulationDriver | Sending exit signal to remote... (tt_sim_communicator.cpp:62)
```


## Adapting the template to your project

### Rename the executable

In `CMakeLists.txt`, change:

```cmake
set(APP_NAME "my_app")
```

### Add source files

```cmake
add_executable(${APP_NAME}
    src/main.cpp
    src/my_other_file.cpp
)
```

### Add your own kernels

Device kernels (reader, writer, compute) live in `kernels/`. They are
referenced in host code by a **path relative to the repository root**:

```cpp
CreateKernel(
    program,
    "kernels/dataflow/my_reader.cpp",   // relative path
    core,
    DataMovementConfig{...}
);
```

TT-Metal compiles kernels at runtime (JIT) using the RISC-V / SFPI toolchains
it ships with — you do not compile them separately.


## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `TT_METAL_HOME is not set` | Env var missing | `export TT_METAL_HOME=...` |
| `libtt_metal.so: not found` | Wrong build dir | Pass `-DTT_METAL_BUILD_DIR=...` |
| Kernel not found at runtime | Running from wrong directory | `cd` to repo root first |
| `undefined symbol` link errors | Compiler mismatch | Use the same clang version as tt-metal |

---

## License

MIT — see [LICENSE](LICENSE).
