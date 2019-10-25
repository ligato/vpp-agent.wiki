This document provides info about working with Protobuf files and using Protobuf compiler for generating Go code.

## Package Naming

Package sub-names should be short and descriptive, and can use abbreviations if necessary. Package sub-names should only include characters in the range [a-z0-9], i.e always lowercase and with only letter and digit characters. If names get too long or have underscores, the generated stubs in certain languages are less than idiomatic.

Package sub-names cannot be any of the following.

- internal - This is effectively a reserved keyword in Golang and results in the generated package not being accessible outside of it's context.
- public - This is a reserved keyword in many languages.
- private - This is a reserved keyword in many languages.
- protected - This is a reserved keyword in many languages.
- std - While not a reserved keyword in C++, this results in generated C++ stubs that do not compile.

