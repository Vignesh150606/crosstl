# CrossTL translation matrix: OpenCL C to Rust

Measured on commit [`22027bc`](https://github.com/CrossGL/crosstl/commit/22027bc98b3301914d47e05074983eeed70acf0e) at 2026-12-24T03:29:05Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 78.4 %: 200 supported, 41 refused, 14 wrong, 1 untested.

## Gaps

<details>
<summary>55 gaps: 41 refused, 14 wrong</summary>

Wrong, by cause:

- `error[E0425]: cannot find type 'ptr' in this scope` (12): `buffer-element-argument`, `buffer-in-helper`, `conditional-side-effect`, `indexed-compound-assignment`, `inout-argument-lvalues`, `inout-parameter`, `loop-condition-call`, `out-parameter`, `out-parameter-forwarding`, `pointer-local`, `shared-memory-in-helper`, `void-return`
- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (2): `struct-buffer-metal-vector`, `vector-conversion`

Refused, by diagnostic:

- `project.translate.rust-fixed-sampler-state-unsupported: FixedSamplerStateUnsupportedError: fixed sampler state sampler(...) cannot be expressed for rust: rust has no shader-declared sampler state (target rust) [project.translate.rust-fixed-sampler-state-unsupported]` (8): `sampled-texture`, `shared-sampler`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: constant block 'probe_Args': type 'f32' has no uniform-block layout (target rust) [project.translate.rust-lowering-unsupported]` (6): `uniform-cbuffer-vector`, `uniform-members`, `uniform-metal-vector`, `uniform-std140-array`, `uniform-std140-vector`, `uniform-vector-packing`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (image2D) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]` (3): `read-write-image`, `storage-image`, `unorm-storage-image`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: <feature>'s location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]` (2): `atomic_load`, `atomic_store`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: '<feature>' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]` (2): `subgroup-size`, `subgroup-size-in-helper`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `distance`, `select`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: constant block 'probe_Args': type 'u32' has no uniform-block layout (target rust) [project.translate.rust-lowering-unsupported]` (2): `uniform-bool`, `uniform-unsigned`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'any' has no rust-gpu lowering for these operands; function: 'all' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `integer-vector-comparison`, `vector-comparison`
- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`
- `project.translate.rust-ast-node-unlowered: GeneratedAstTextError: the rust emitter has no lowering for an AST node and printed it instead of rust code: PointerAccessNode(pointer=IdentifierNode(name=q), member=a) = (PointerAccessNode(pointer=IdentifierNode(name=q), member=a) + v[N]); (target rust) [project.translate.rust-ast-node-unlowered]`: `aggregate-inout-parameter`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicAdd's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicCompSwap's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicExchange's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: constant block 'probe_Args': type 'i32' has no uniform-block layout (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-integer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (image1D) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-1d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (image2DArray) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (image3D) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-3d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (imageBuffer) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]`: `storage-texel-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage image 'img' (uimage2D) has no format layout qualifier, and rust-gpu storage images without a format need the StorageImage*WithoutFormat capabilities (target rust) [project.translate.rust-lowering-unsupported]`: `integer-storage-image`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: atomic: atomicMax's location is not in a storage buffer or workgroup memory, so no other invocation shares it; atomic: atomicMin's location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-`: `atomic-min-max`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: Hypot not supported yet`: `hypot`

</details>
