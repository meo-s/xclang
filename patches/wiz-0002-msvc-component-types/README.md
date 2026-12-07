# Microsoft component types in source analysis

In clang-cl syntax-only jobs, the active `/clr`, `/clr:netcore` or `/ZW` selects the corresponding component language. This patch parses source-declared ref, value and interface records, member access through a handle, and constructor expressions spelled `gcnew` (CLI) or `ref new` (CX). The AST preserves the handle's pointee, canonical type, spelling and serialized representation. Constructors use C++ initialization and overload resolution. A managed allocation has no native allocation function.

This implements a subset for indexing. Assembly and WinMD import, managed properties, delegates, generic constraints, ABI projection and managed code generation require further work. The component modes do not implement the full CLI or CX type systems.
Upstream: maintained in the Wiz fork of xclang.
From: source analysis of dotnet/wpf and WinObjC using their MSVC compile commands.
Checked: the Clang Sema regression case, the toolchain smoke check, a handle saved in a PCH and reloaded in another process, and clice definition queries for member access and native-pointer/handle overloads.
