cmake_minimum_required(VERSION 3.26)
project(opengl_studying)
set(CMAKE_CXX_STANDARD 20)

# ---- Paths to your local SOIL2 build ----
set(SOIL2_ROOT "/Users/mba/Documents/SOIL2-master")
set(SOIL2_INCLUDE_DIR "${SOIL2_ROOT}/src")
set(SOIL2_LIB_DEBUG   "${SOIL2_ROOT}/lib/macosx/libsoil2-debug.a")
set(SOIL2_LIB_RELEASE "${SOIL2_ROOT}/lib/macosx/libsoil2.a")


# Make SOIL2 an imported target so we can link it cleanly
add_library(SOIL2 STATIC IMPORTED GLOBAL)
set_target_properties(SOIL2 PROPERTIES
        IMPORTED_CONFIGURATIONS "Debug;Release"
        IMPORTED_LOCATION_DEBUG   "${SOIL2_LIB_DEBUG}"
        IMPORTED_LOCATION_RELEASE "${SOIL2_LIB_RELEASE}"
        INTERFACE_INCLUDE_DIRECTORIES "${SOIL2_INCLUDE_DIR}"
)

# ---- Your app ----
add_executable(opengl_studying
        ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp   # <-- no leading slash
)

# Link phase (Xcode step 5)
# --- add below your existing find_package(OpenGL REQUIRED) ---
find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)     # provides target: GLEW::GLEW
find_package(glfw3 REQUIRED)    # provides target: glfw
target_link_libraries(opengl_studying PRIVATE
        OpenGL::GL
        SOIL2
        GLEW::GLEW
        glfw
)

# macOS frameworks that are commonly needed when you add GLFW later
if(APPLE)
    target_compile_definitions(opengl_studying PRIVATE GL_SILENCE_DEPRECATION)
    target_link_libraries(opengl_studying PRIVATE "-framework Cocoa" "-framework IOKit")
endif()