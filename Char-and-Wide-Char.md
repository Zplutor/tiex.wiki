By default, tiex chooses char or wide char as the element of strings, according to the operating system. The rule is:
* Wide char on Windows;
* Char on other operating system.

You can override the default choice by adding a pre-defined macro `TIEX_USE_WCHAR`. Specify its value to non zero to use wide char, or zero to use char.

Tiex provides several types and macros to abstract this difference. Their definition would be changed according to the choice. They are:
* `tiex::Char`, the type of characters, defined as `char` or `wchar_t`.
* `tiex::String`, the type of strings, defined as `std::basic_string<tiex::Char>`.
* `TIEX_LITERAL(x)`, the macro to define string literals, defined as `x` or `L##x`.
* `TIEX_STRING(x)`, the macro to define strings, defined as `tiex::String(TIEX_LITERAL(x))`.