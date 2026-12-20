cmake_minimum_required(VERSION 3.16)

project(graphics-programming-uni-cpp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)

set(SHIM_DIR "${CMAKE_CURRENT_BINARY_DIR}/shim")
file(MAKE_DIRECTORY "${SHIM_DIR}/GL")

file(WRITE "${SHIM_DIR}/compat.h" [[
#pragma once
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <cmath>
#include <vector>
#include <array>
#include <string>
#include <map>
#include <unordered_map>
#include <algorithm>
#include <memory>

#ifndef _WIN32
struct BITMAPINFOHEADER {
	std::uint32_t biSize;
	std::int32_t biWidth;
	std::int32_t biHeight;
	std::uint16_t biPlanes;
	std::uint16_t biBitCount;
	std::uint32_t biCompression;
	std::uint32_t biSizeImage;
	std::int32_t biXPelsPerMeter;
	std::int32_t biYPelsPerMeter;
	std::uint32_t biClrUsed;
	std::uint32_t biClrImportant;
};

#include <GL/gl.h>
inline void glGenTextures(GLsizei n, std::size_t* out) {
	std::vector<GLuint> tmp(n > 0 ? n : 0);
	glGenTextures(n, tmp.data());
	for (GLsizei i = 0; i < n; ++i) out[i] = tmp[i];
}
inline void glDeleteTextures(GLsizei n, const std::size_t* in) {
	std::vector<GLuint> tmp(n > 0 ? n : 0);
	for (GLsizei i = 0; i < n; ++i) tmp[i] = static_cast<GLuint>(in[i]);
	glDeleteTextures(n, tmp.data());
}
#endif
]])

file(WRITE "${SHIM_DIR}/GL/GL.h" "#pragma once\n#include <GL/gl.h>\n")
file(WRITE "${SHIM_DIR}/GL/GLU.h" "#pragma once\n#include <GL/glu.h>\n")
file(WRITE "${SHIM_DIR}/Windows.h" "#pragma once\n")
file(WRITE "${SHIM_DIR}/imguiHelper.h"
	"#pragma once\n#include \"${CMAKE_CURRENT_SOURCE_DIR}/includes/namespaces/ImGuiHelper.h\"\n")

add_executable(graphics-programming-uni-cpp
	includes/_Libraries/FontAwesome/font_awesome.cpp
	includes/_Libraries/imgui/backends/imgui_impl_glut.cpp
	includes/_Libraries/imgui/backends/imgui_impl_opengl2.cpp
	includes/_Libraries/imgui/imgui.cpp
	includes/_Libraries/imgui/imgui_draw.cpp
	includes/_Libraries/imgui/imgui_tables.cpp
	includes/_Libraries/imgui/imgui_widgets.cpp
	src/main.cpp
	src/FastInvSqrt.cpp
	src/classes/Camera.cpp
	src/classes/GL_entry_point.cpp
	src/classes/Lighting.cpp
	src/classes/Mesh.cpp
	src/classes/Model.cpp
	src/classes/Scene.cpp
	src/classes/Transform.cpp
	src/namespaces/GLExtras.cpp
	src/namespaces/GLUTCallbacks.cpp
	src/namespaces/ImGuiHelper.cpp
	src/namespaces/UserInput.cpp
	src/structs/Texture2D.cpp
)

target_include_directories(graphics-programming-uni-cpp PRIVATE
	"${SHIM_DIR}"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/classes"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/namespaces"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/structs"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/_Libraries"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/_Libraries/imgui"
	"${CMAKE_CURRENT_SOURCE_DIR}/includes/_Libraries/imgui/backends"
)

target_compile_definitions(graphics-programming-uni-cpp PRIVATE
	__int16=short
	__int32=int
	__int64=long
)

if(NOT WIN32)
	target_compile_options(graphics-programming-uni-cpp PRIVATE
		-Wall
		-Wextra
		-Wno-invalid-constexpr
		-Wno-unused-parameter
		-Wno-c++11-narrowing
	)
	target_compile_options(graphics-programming-uni-cpp PRIVATE -include "${SHIM_DIR}/compat.h")
else()
	target_compile_definitions(graphics-programming-uni-cpp PRIVATE WIN32 _CONSOLE)
endif()

target_link_libraries(graphics-programming-uni-cpp PRIVATE OpenGL::GL OpenGL::GLU GLUT::GLUT)

foreach(resource_dir models textures fonts)
	add_custom_command(TARGET graphics-programming-uni-cpp POST_BUILD
		COMMAND "${CMAKE_COMMAND}" -E copy_directory
			"${CMAKE_CURRENT_SOURCE_DIR}/${resource_dir}"
			"$<TARGET_FILE_DIR:graphics-programming-uni-cpp>/${resource_dir}"
		COMMENT "Copying ${resource_dir} assets"
	)
endforeach()

set_target_properties(graphics-programming-uni-cpp PROPERTIES
	VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
)
