# xclang for Wiz

These LLVM patches support MSVC source analysis and static linking. The `wiz-*` patches
apply after the numbered xclang patches and appear in the `XCLANG_PATCHES` manifest.

## Patch series

| Patch | What it changes |
| --- | --- |
| [`wiz-0001`](patches/wiz-0001-msvc-native-declarations/README.md) | Recognizes native MSVC declaration spellings. |
| [`wiz-0002`](patches/wiz-0002-msvc-component-types/README.md) | Preserves Microsoft component types and handles in the AST. |
| [`wiz-0003`](patches/wiz-0003-winrt-metadata-and-partial-classes/README.md) | Reads WinMD references and combines partial WinRT classes. |
| [`wiz-0004`](patches/wiz-0004-winrt-projections/README.md) | Resolves projected WinRT members and conversions. |
| [`wiz-0005`](patches/wiz-0005-winrt-native-runtime/README.md) | Supports the v141 WinRT runtime headers and explicit event accessors. |
| [`wiz-0006`](patches/wiz-0006-msvc-type-library-import/README.md) | Reads MSVC-generated type library headers and applies native conversion and lookup rules. |
| [`wiz-0007`](patches/wiz-0007-msvc-import-handler/README.md) | Passes active native `#import` directives to the embedding compiler for header generation. |
| [`wiz-0008`](patches/wiz-0008-msvc-smallvector-inline/README.md) | Lets Clang emit inline SmallVector members when linking against MSVC-built static LLVM. |

To check `wiz-0008`, compile a SmallVector constructor and resize call with
`clang++ -O0 -DLLVM_BUILD_STATIC` for the MSVC target. Link the object against
`LLVMSupport`, which supplies the out-of-line growth methods.

The [toolchain smoke tests](tests/toolchain/smoke.ts) cover the patch series.
Record Wiz patch summaries here and keep verification details beside each patch.
For upstream changes, follow the [LLVM patch guide](.claude/skills/llvm-patch/SKILL.md).
