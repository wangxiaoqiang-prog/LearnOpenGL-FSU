cmake_minimum_required(VERSION 3.16)
project(LearnOpenGL_FSU LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 1. Automatically fetch and build GLFW 3.4 and GLM 1.0.1 for the host platform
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

# 2. Generate root_directory.h so FileSystem::getPath("resources/...") resolves asset paths
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/configuration/root_directory.h.in
    ${CMAKE_BINARY_DIR}/configuration/root_directory.h
)

# 3. Build shared loader and image utilities (glad & stb_image) as a static library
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

# Silence OpenGL deprecation warnings on macOS
if(APPLE)
    target_compile_definitions(common_opengl PUBLIC GL_SILENCE_DEPRECATION)
endif()

# 4. Discover and build all runnable demos in 1.getting_started and 2.lighting
file(GLOB CHAPTER_DIRS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
    "src/1.getting_started/*"
    "src/2.lighting/*"
)

foreach(CHAPTER_DIR ${CHAPTER_DIRS})
    if(IS_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}")
        get_filename_component(DEMO_NAME ${CHAPTER_DIR} NAME)
        file(GLOB DEMO_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/${CHAPTER_DIR}/*.cpp")

        # Filter out incomplete exercise snippets that lack #include or int main()
        set(IS_RUNNABLE_PROGRAM FALSE)
        foreach(SRC_FILE ${DEMO_SOURCES})
            file(READ "${SRC_FILE}" SRC_CONTENT)
            string(FIND "${SRC_CONTENT}" "#include" HAS_INCLUDE)
            string(REGEX MATCH "int[ \t\r\n]+main[ \t\r\n]*\\(" MATCH_MAIN "${SRC_CONTENT}")
            if(NOT HAS_INCLUDE EQUAL -1 AND MATCH_MAIN)
                set(IS_RUNNABLE_PROGRAM TRUE)
            endif()
        endforeach()

        if(DEMO_SOURCES AND IS_RUNNABLE_PROGRAM)
            add_executable(${DEMO_NAME} ${DEMO_SOURCES})
            target_link_libraries(${DEMO_NAME} PRIVATE common_opengl)

            # Copy chapter shader files (.vs, .fs, .gs) next to the compiled executable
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

            # Set Visual Studio debugger working directory to the executable output folder
            set_target_properties(${DEMO_NAME} PROPERTIES
                VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:${DEMO_NAME}>"
            )
        endif()
    endif()
endforeach()