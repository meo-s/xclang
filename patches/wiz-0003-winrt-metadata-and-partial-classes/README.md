# Native Windows Runtime metadata and partial classes

In clang-cl syntax analysis, `/ZW /FUfile.winmd` imports names from Windows Runtime metadata into the Clang AST. Relative references use the working directory and `/AI` search directories. The file participates in ordinary dependency tracking. Import covers named types, class inheritance, integer enum constants, simple method signatures and getter/setter properties. Binary declarations have no navigable source location. Generic signatures, array projection, delegates, events and source C++/CX properties are outside this patch.

A `partial ref class` preceding its full definition contributes its bases and members with their original source locations. Pending fragments survive a PCH boundary. Constant evaluation handles a component allocation that has no native allocation function.

Upstream: maintained in the Wiz fork of xclang.
From: indexing WinObjC's UIKit.Xaml with native Windows SDK and Visual C++ metadata.
Checked: Clang driver and PCH regression inputs, definition lookup and typed hover in TextField.xaml.cpp, and reindexing after replacing a referenced WinMD.
