### grpc and protobuf with cmake-conan

Notes:
- `grpc` and `protobuf` are used with `shared=True` in the host ("target") context
- The `tool_requires` for both grpc and protobuf should resolve with `shared=False` in the "build" context - they are statically linked and should not present runtime shared library problems


```
cmake --preset default
cmake --build --preset default
```