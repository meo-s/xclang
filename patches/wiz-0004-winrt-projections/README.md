# Windows Runtime members, generic signatures and conversions

In clang-cl syntax analysis, `/ZW /ZW:nostdlib` enables C++/CX with explicit metadata references. WinMD imports supply generic interfaces, fields, constructors, properties and event accessors. Registering a handler calls the metadata add method and yields its registration token. Removing it calls the remove method. Binding a delegate to a receiver and member function checks the callback against the delegate's `Invoke` signature.

Source properties validate accessor signatures and support static and
out-of-line accessors. A ref class member's `this` has handle type. String
literals convert to the imported `Platform::String^` type, including in a
property assignment. WinRT type traits and checked casts retain their kinds
in dependent expressions.

- Upstream: maintained in the Wiz fork of xclang.
- From: WinObjC UIKit.Xaml, its XAML-generated declarations, and Visual C++ and Windows SDK headers.
- Checked: the Clang driver and PCH regression inputs, the toolchain smoke check,
  and WinObjC UIKit.Xaml Release Win32. MSVC v141 and Windows SDK 10.0.14393.0
  compiled all 11 project sources and both XAML-generated sources. clice indexed all 13.
  The full analysis reported diagnostics in runtime headers, generated code,
  and application sources.
