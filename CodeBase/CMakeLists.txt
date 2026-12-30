add_library(CodeBase STATIC
    include/Eugenix/Engine.hpp
    src/Engine.cpp
)

target_compile_features(CodeBase PUBLIC cxx_std_20)
target_include_directories(CodeBase PUBLIC include)
