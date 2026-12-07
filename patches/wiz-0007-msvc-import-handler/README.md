# Native MSVC type library import handler

Tools embedding Clang can install a thread-local handler for the Wiz
`ms_native_cl` language feature. The preprocessor calls it on each active
native C++ `#import` with the expanded filename, attribute tokens, compilation
target, include search directories, and a live macro and keyword lookup. The
handler returns the path to the C++ header that Clang should enter, or a
diagnostic at the directive. The handler may request the implicit MSVC comdef.h
first. Clang freezes the directive arguments, processes that header, and
resumes the import with its updated macro definitions.

Clang with no installed handler continues to consume the MSVC-generated
headers described in wiz-0006. Objective-C retains its usual `#import`.

- Upstream: maintained in the Wiz fork of xclang.
- Checked: a ToolInvocation linked against the patched clangLex processed
  macro-expanded attributes in a nested header, ignored an inactive import,
  preserved __COUNTER__ across the implicit comdef.h, respected an explicit
  #undef after that header, found a macro restored from a PCH and observed its
  subsequent #undef, reported warnings and an error at the original directive,
  and parsed a generated header with the handler unset.
