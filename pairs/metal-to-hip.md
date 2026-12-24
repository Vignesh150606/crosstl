# CrossTL translation matrix: Metal to HIP

Measured on commit [`22027bc`](https://github.com/CrossGL/crosstl/commit/22027bc98b3301914d47e05074983eeed70acf0e) at 2026-12-24T03:29:05Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature HIP has too straight to HIP, and hipcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.6 %: 288 supported, 4 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>4 gaps: 4 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.hip-lowering-unsupported: HipLoweringRefused: HIP cannot lower N constructs: function: call to 'atomicLoad', a built-in function of another shading language that HIP does not define and the program does not declare; function: call to 'atomicStore', a built-in function of another shading language that HIP does not define and the program does not` (4): `atomic-add`, `atomic-compare-exchange`, `atomic-exchange`, `atomic-min-max`

</details>
