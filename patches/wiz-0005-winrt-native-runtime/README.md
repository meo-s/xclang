# Native v141 Windows Runtime analysis

In clang-cl syntax analysis, the v141 runtime uses built-in aliases in the `default` namespace, GUID types, WinRT type traits, boxing and `T::typeid`. The frontend projects the SDK metadata types and uses them in overload resolution. C++/CX source events expose typed registration and removal. Explicit interface implementations resolve their base methods, including when a class template supplies the base. Command consumers can request delayed template parsing only for system headers to retain the bodies of project templates in the AST.

Custom events support inline and out-of-line `raise` definitions. The
regression inputs exercise the traits, GUID layout, reflection, event
access, delegate signatures, explicit overrides, and template parsing.
WinObjC UIKit.Xaml's 11 project sources and two XAML-generated sources were
indexed with the original Release Win32 commands, MSVC v141 headers, Windows
SDK 10.0.14393.0, and a clice-generated precompiled header.

- Upstream: maintained in the Wiz fork of xclang.
- From: the v141 Visual C++ runtime and Windows SDK headers used by WinObjC UIKit.Xaml.
- Checked: the Clang WinRT runtime fixtures and the WinRT type trait in the
  toolchain smoke check.
