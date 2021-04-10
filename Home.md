Welcome to the quickjs-build wiki!

```cmake
add_custom_command(
  OUTPUT repl.c qjscalc.c
  COMMAND qjsc -c -o ${CMAKE_CURRENT_BINARY_DIR}/repl.c -m
          ${CMAKE_CURRENT_SOURCE_DIR}/src/repl.js
  COMMAND qjsc -c -o ${CMAKE_CURRENT_BINARY_DIR}/qjscalc.c -m
          ${CMAKE_CURRENT_SOURCE_DIR}/src/qjscalc.js
  DEPENDS qjsc)

add_executable(quickjs src/qjs.c
        ${CMAKE_CURRENT_BINARY_DIR}/qjscalc.c
        ${CMAKE_CURRENT_BINARY_DIR}/repl.c
```