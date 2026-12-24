# CrossTL translation matrix: CUDA to WGSL

Measured on commit [`22027bc`](https://github.com/CrossGL/crosstl/commit/22027bc98b3301914d47e05074983eeed70acf0e) at 2026-12-24T03:29:05Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.0 %: 227 supported, 6 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 6 refused, 1 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe`: `texture-1d`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support <feature> inside helper function builtin_value; keep it directly in compute entry points` (4): `local-invocation-index-in-helper`, `num-subgroups-in-helper`, `subgroup-id-in-helper`, `subgroup-invocation-id-in-helper`
- `project.translate.wgsl-pointer-type-unsupported: WGSLPointerTypeUnsupportedError: WGSL target cannot represent CrossGL pointer type 'ptr<f32>': the spelling carries no address space, and WGSL pointers must name one (ptr<address-space, T>) (target wgsl) [project.translate.wgsl-pointer-type-unsupported]`: `pointer-local`
- `project.translate.wgsl-pointer-type-unsupported: WGSLPointerTypeUnsupportedError: WGSL target cannot represent CrossGL pointer type 'ptr<i32>': the spelling carries no address space, and WGSL pointers must name one (ptr<address-space, T>) (target wgsl) [project.translate.wgsl-pointer-type-unsupported]`: `buffer-in-helper`

</details>
