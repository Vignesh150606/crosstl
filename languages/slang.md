<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Slang

Measured on commit [`8075b4f`](https://github.com/CrossGL/crosstl/commit/8075b4f849d8f7bf354064fca821830f02fc77d0) at 2026-12-24T04:45:18Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/slang.rst) describes how CrossTL translates Slang.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 95.1 % | 678 | 34 | 1 | 9 | 490 on vulkan-lavapipe | slangc (2026.20) |
| input | 94.7 % | 675 | 38 | 0 | 9 | 489 on vulkan-lavapipe | slangc (2026.20) |

## Feature lists

- [Slang v2026.20 core module: HLSL-compatible built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/hlsl.meta.slang), pinned at `d9ede2dd5836`
- [Slang v2026.20 core module: core built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/core.meta.slang), pinned at `d9ede2dd5836`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 37/37 | 37/37 |
| control-flow | 62/62 | 62/62 |
| function | 310/343 | 306/343 |
| graphics | 66/67 | 66/67 |
| operator | 51/51 | 51/51 |
| resource | 68/69 | 69/69 |
| stage | 14/14 | 14/14 |
| type | 70/70 | 70/70 |

## Translation pairs

The cells of the translation matrix that translate Slang straight to another language or another language straight to it, measured on commit [`22027bc`](https://github.com/CrossGL/crosstl/commit/22027bc98b3301914d47e05074983eeed70acf0e) at 2026-12-24T03:29:05Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Slang | CUDA | [98.9 %](../pairs/slang-to-cuda.md) | 265 | 3 | 0 | 0 | compile-only |
| Slang | GLSL ES | [97.2 %](../pairs/slang-to-gles.md) | 458 | 13 | 0 | 7 | compile-only |
| Slang | GLSL | [97.7 %](../pairs/slang-to-glsl.md) | 509 | 7 | 5 | 0 | yes |
| Slang | HIP | [98.5 %](../pairs/slang-to-hip.md) | 266 | 3 | 1 | 0 | compile-only |
| Slang | HLSL | [95.0 %](../pairs/slang-to-hlsl.md) | 516 | 11 | 16 | 0 | yes |
| Slang | Metal | [98.9 %](../pairs/slang-to-metal.md) | 439 | 4 | 1 | 0 | compile-only |
| Slang | Mojo | [93.4 %](../pairs/slang-to-mojo.md) | 228 | 15 | 1 | 0 | compile-only |
| Slang | Rust | [88.7 %](../pairs/slang-to-rust.md) | 417 | 48 | 5 | 0 | yes |
| Slang | SPIR-V | [96.8 %](../pairs/slang-to-spirv.md) | 486 | 11 | 5 | 0 | yes |
| Slang | WebGL | [88.2 %](../pairs/slang-to-webgl.md) | 15 | 2 | 0 | 0 | compile-only |
| Slang | WGSL | [96.1 %](../pairs/slang-to-wgsl.md) | 373 | 9 | 6 | 1 | yes |
| CUDA | Slang | [91.6 %](../pairs/cuda-to-slang.md) | 274 | 25 | 0 | 0 | yes |
| GLSL ES | Slang | [98.2 %](../pairs/gles-to-slang.md) | 444 | 8 | 0 | 7 | compile-only |
| GLSL | Slang | [97.0 %](../pairs/glsl-to-slang.md) | 490 | 13 | 2 | 0 | yes |
| HIP | Slang | [92.0 %](../pairs/hip-to-slang.md) | 276 | 24 | 0 | 0 | yes |
| HLSL | Slang | [97.6 %](../pairs/hlsl-to-slang.md) | 518 | 10 | 3 | 0 | yes |
| Metal | Slang | [95.0 %](../pairs/metal-to-slang.md) | 419 | 18 | 4 | 0 | yes |
| Mojo | Slang | [69.5 %](../pairs/mojo-to-slang.md) | 169 | 69 | 5 | 0 | yes |
| OpenCL C | Slang | [89.2 %](../pairs/opencl-to-slang.md) | 239 | 26 | 3 | 0 | yes |
| Rust | Slang | [79.3 %](../pairs/rust-to-slang.md) | 386 | 66 | 35 | 0 | yes |
| SPIR-V | Slang | [94.3 %](../pairs/spirv-to-slang.md) | 459 | 18 | 10 | 0 | yes |
| WebGL | Slang | [100.0 %](../pairs/webgl-to-slang.md) | 267 | 0 | 0 | 0 | compile-only |
| WGSL | Slang | [96.5 %](../pairs/wgsl-to-slang.md) | 360 | 8 | 5 | 1 | yes |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:slang%20label:direction:output)):

- `on vulkan-lavapipe as SPIR-V from slangc, the translation computes different results from the native probe`: `uniform-metal-vector`

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (25): `GetClusterID`, `GetLssPositionsAndRadii`, `GetSpherePositionAndRadius`, `InterlockedAddF16Emulated`, `InterlockedAddF16x2`, `IsLssHit`, `IsSphereHit`, `RayCurrentTime`, `ReportHitOptix`, `TraceMotionRay`, `coopVecLoad`, `coopVecLoadCoherent`, `coopVecLoadGroupshared`, `debugBreak`, `defaultGetDescriptorFromHandle`, `f32tof16_`, `getDescriptorFromDescriptorHeapEXT`, `getDescriptorFromDynamicResourceHeap`, `getDescriptorFromExplicitHeapIndex`, `getStringHash`, `loadAligned`, `makeTuple`, `nonuniform`, `storeAligned`, `usesNativeSpirvDescriptorHandle`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'CoopVec' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (6): `coopVecMatMul`, `coopVecMatMulAdd`, `coopVecMatMulAddPacked`, `coopVecMatMulPacked`, `coopVecOuterProductAccumulate`, `coopVecReduceSumAccumulate`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'Tuple' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for slang (target slang) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

Untested, by reason:

- `needs the OptiX SDK headers, which the CUDA toolkit does not include` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
- `the probe itself is rejected: error: slangc exited with status -11 and no message`: `createDynamicObject`

### Input

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (25): `GetClusterID`, `GetLssPositionsAndRadii`, `GetSpherePositionAndRadius`, `HitTriangleVertexPosition`, `IsLssHit`, `IsSphereHit`, `RayCurrentTime`, `ReorderThread`, `ReportHitOptix`, `TraceMotionRay`, `coopVecLoad`, `coopVecLoadCoherent`, `coopVecLoadGroupshared`, `debugBreak`, `defaultGetDescriptorFromHandle`, `f32tof16_`, `getDescriptorFromDescriptorHeapEXT`, `getDescriptorFromDynamicResourceHeap`, `getDescriptorFromExplicitHeapIndex`, `getStringHash`, `loadAligned`, `makeTuple`, `nonuniform`, `storeAligned`, `usesNativeSpirvDescriptorHandle`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'CoopVec' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (6): `coopVecMatMul`, `coopVecMatMulAdd`, `coopVecMatMulAddPacked`, `coopVecMatMulPacked`, `coopVecOuterProductAccumulate`, `coopVecReduceSumAccumulate`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang <feature> has no CrossGL atomic operation (target cgl) [project.translate.slang-import-unsupported]` (2): `InterlockedAddF16Emulated`, `InterlockedAddF16x2`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareStoreFloatBitwise needs a float location (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareStoreFloatBitwise`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareExchangeFloatBitwise takes N arguments, not N (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareExchangeFloatBitwise`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'Tuple' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for slang (target slang) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

Untested, by reason:

- `needs the OptiX SDK headers, which the CUDA toolkit does not include` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
- `the probe itself is rejected: error: slangc exited with status -11 and no message`: `createDynamicObject`
