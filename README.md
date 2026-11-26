# CUDA Path Tracer

A **C++17 and CUDA** path tracer for triangle-mesh scenes, with GPU-built acceleration structures and parallel light-path sampling.

This project reflects my interest in graphics and parallel computing: how scene layout, work decomposition, and memory use affect rendering performance. It includes a CPU renderer for comparison, scene files, mesh assets, and sample PPM images.

## Rendering pipeline

1. **Prepare the scene.** Load a `.rtscene` file and flatten objects into triangles and materials.
2. **Build an acceleration structure.** Generate Morton codes on the GPU, sort triangles with Thrust, and construct a bounding volume hierarchy (BVH).
3. **Trace samples in parallel.** Cache the first intersection for each subpixel, then trace individual path samples in CUDA kernels.
4. **Combine samples.** Use Thrust reductions to accumulate radiance per pixel and write the final image as PPM.

Render controls include image dimensions, samples per pixel, supersampling, maximum bounces, and a random seed.

## Build and run

Use a Linux environment with **GNU Make**, the **CUDA Toolkit**, a compatible host C++ compiler, and an NVIDIA GPU.

```bash
make path_tracing
./path_tracing scenes/cornell_box.rtscene --output render.ppm
```

The Makefile targets **sm_80 and sm_90** by default. For a different GPU, override the flags with its supported architecture; for example, for an sm_86 GPU:

```bash
make path_tracing NVCCFLAGS="-std=c++17 -O3 -arch=sm_86"
```

Run commands from the repository root. To override scene settings:

```bash
./path_tracing scenes/cornell_box.rtscene --width 256 --height 256 \
  --samples_per_pixel 16 --supersampling_factor 1 --max_bounces 5 \
  --seed 42 --output render.ppm
```

The program reports rendering time and writes the image to the selected path. Open the output in a viewer supporting PPM.

## CPU comparison and image checks

The CPU renderer is also built with `nvcc` and uses OpenMP:

```bash
make cpu_path_tracing
./cpu_path_tracing scenes/cornell_box.rtscene --output cpu-render.ppm
```

To report image error against a reference, use matching scene settings and seed:

```bash
./path_tracing scenes/cornell_box.rtscene --output gpu-render.ppm \
  --correctness-check cpu-render.ppm
```

A reference without an error threshold produces an error measurement rather than a PASS/FAIL verdict. When measuring performance, keep rendering settings fixed and record the GPU, compiler, and repeated timings.

## Project layout

| File | Purpose |
| :--- | :--- |
| `path_tracing.cu` | CUDA rendering kernels and BVH construction |
| `cpu_path_tracing.cu` | CPU rendering implementation |
| `main.cu` | Render execution, timing, output, and reference comparison |
| `geometry.cuh`, `graphics.cuh` | Geometry, rays, materials, and rendering types |
| `utils.cuh` | Scene loading, command-line options, and PPM utilities |
| `scenes/` | Scene descriptions and mesh assets |
| `images/` | Sample renders |

Memory use grows with image size, supersampling, and samples per pixel: the GPU renderer stores a color for every path sample before reduction. Start with small settings when exploring larger scenes.
