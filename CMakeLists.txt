cmake_minimum_required(VERSION 3.16)
project(LearnOpenGL_Course LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 1. 自动从 GitHub 拉取并按本机架构编译 GLFW 3.4 与 GLM 1.0.1（免去学生手动配库）
include(FetchContent)

set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)

FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG        3.4
    GIT_SHALLOW    TRUE
)

FetchContent_Declare(
    glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG        1.0.1
    GIT_SHALLOW    TRUE
)

FetchContent_MakeAvailable(glfw glm)
find_package(OpenGL REQUIRED)

# 2. 保留原版 LearnOpenGL 的路径生成机制，确保 FileSystem::getPath("resources/...") 正常读取贴图
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/configuration/root_directory.h.in
    ${CMAKE_BINARY_DIR}/configuration/root_directory.h
)

# 3. 将共用的 glad.c 和 stb_image.cpp 编译为静态库，避免 40 多个示例重复编译
add_library(common_opengl STATIC
    src/glad.c
    src/stb_image.cpp
)

target_include_directories(common_opengl PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/includes
    ${CMAKE_BINARY_DIR}/configuration
)

target_link_libraries(common_opengl PUBLIC
    glfw
    glm::glm
    OpenGL::GL
    ${CMAKE_DL_LIBS}
)

if(APPLE)
    target_compile_definitions(common_opengl PUBLIC GL_SILENCE_DEPRECATION)
endif()

# 4. 自动扫描并生成 1.getting_started 和 2.lighting 下的每一个独立可执行程序
file(GLOB CHAPTER_DIRS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
    "src/1.getting_started/*"
    "src/2.lighting/*"
)

foreach(CHAPTER_DIR ${CHAPTER_DIRS})
    if(IS_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}")
        get_filename_component(DEMO_NAME ${CHAPTER_DIR} NAME)
        file(GLOB DEMO_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}/*.cpp")

        if(DEMO_SOURCES)
            add_executable(${DEMO_NAME} ${DEMO_SOURCES})
            target_link_libraries(${DEMO_NAME} PRIVATE common_opengl)

            # 关键修复：编译后自动将该章节的 .vs / .fs 着色器复制到可执行文件同级目录
            file(GLOB DEMO_SHADERS
                "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}/*.vs"
                "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}/*.fs"
                "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}/*.gs"
            )
            if(DEMO_SHADERS)
                add_custom_command(TARGET ${DEMO_NAME} POST_BUILD
                    COMMAND ${CMAKE_COMMAND} -E copy_if_different
                        ${DEMO_SHADERS}
                        "$<TARGET_FILE_DIR:${DEMO_NAME}>"
                )
            endif()

            # 统一 Visual Studio 调试时的工作目录，防止相对路径找不到着色器
            set_target_properties(${DEMO_NAME} PROPERTIES
                VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:${DEMO_NAME}>"
            )
        endif()
    endif()
endforeach()