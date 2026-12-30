add_executable(Sandbox main.cpp)
target_link_libraries(Sandbox PRIVATE CodeBase)

add_test(NAME Sandbox.Smoke COMMAND Sandbox)
