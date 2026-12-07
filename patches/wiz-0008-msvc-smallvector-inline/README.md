# Inline SmallVector members in MSVC static builds

Clang honors the explicit instantiation declaration of
`SmallVectorBase` for inline members. The Visual Studio compiler can
omit those members from its static libraries. Let Clang instantiate
them in MSVC ABI consumers of static LLVM. The out-of-line growth
methods still link to the existing LLVM library.

This is a Wiz compatibility patch. With patched Clang 23.1.6 and
the Visual Studio C++ toolset, compiling a `SmallVector` constructor
and resize call at `-O0` leaves only the growth method undefined.
