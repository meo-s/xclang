# Native MSVC declarations

In MSVC compatibility mode, parse an elaborated in-class constructor name,
let a value hide a same-name class typedef, and attach a deprecated attribute
between a type and a declarator to the declaration. These forms occur in
MPC-BE and the Windows SDK. The declarations retain the original source
locations used by clice.
Upstream: maintained in the Wiz fork of xclang.
From: the MSVC compile command for MPC-BE's FGManager.cpp and the headers it includes.
Checked: the Clang Sema regression case, the toolchain smoke check and clice indexing the original translation unit.
