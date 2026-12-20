cmake_minimum_required(VERSION 3.20)
project(Fluxion VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Options
option(FLUXION_ENABLE_ULTRA "Enable Ultra Mode features (ray tracing paths, higher precision)" ON)
option(FLUXION_BUILD_TESTS "Build unit tests" OFF)

# Output directories
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

# Include directories
include_directories(
    ${CMAKE_SOURCE_DIR}/include
)

# Core sources
set(FLUXION_CORE_SOURCES
    src/core/Application.cpp
    src/core/Engine.cpp
    src/core/Config.cpp
    src/core/Logger.cpp
)

set(FLUXION_RENDER_SOURCES
    src/render/Renderer.cpp
    src/render/Camera.cpp
    src/render/Scene.cpp
    src/render/UltraMode.cpp
)

set(FLUXION_UI_SOURCES
    src/ui/MainWindow.cpp
    src/ui/Viewport.cpp
    src/ui/ControlPanel.cpp
)

set(FLUXION_SCIENCE_SOURCES
    src/science/DynamicalSystem.cpp
    src/science/PhaseSpace.cpp
    src/science/Integrator.cpp
)

set(FLUXION_CELESTIAL_SOURCES
    src/celestial/CelestialBody.cpp
    src/celestial/SolarSystem.cpp
    src/celestial/Ephemeris.cpp
    src/celestial/OrbitalMechanics.cpp
)

set(FLUXION_DISCOVERY_SOURCES
    src/discovery/SymbolicRegression.cpp
    src/discovery/NeuralODE.cpp
    src/discovery/EquationDiscoverer.cpp
)

# Main executable
add_executable(fluxion
    src/main.cpp
    ${FLUXION_CORE_SOURCES}
    ${FLUXION_RENDER_SOURCES}
    ${FLUXION_UI_SOURCES}
    ${FLUXION_SCIENCE_SOURCES}
    ${FLUXION_CELESTIAL_SOURCES}
    ${FLUXION_DISCOVERY_SOURCES}
)

target_include_directories(fluxion PRIVATE
    ${CMAKE_SOURCE_DIR}/include
)

if(FLUXION_ENABLE_ULTRA)
    target_compile_definitions(fluxion PRIVATE FLUXION_ULTRA_MODE=1)
endif()

# Platform specific
if(WIN32)
    target_compile_definitions(fluxion PRIVATE FLUXION_PLATFORM_WINDOWS=1)
elseif(APPLE)
    target_compile_definitions(fluxion PRIVATE FLUXION_PLATFORM_MACOS=1)
else()
    target_compile_definitions(fluxion PRIVATE FLUXION_PLATFORM_LINUX=1)
endif()

# Installation
install(TARGETS fluxion RUNTIME DESTINATION bin)

message(STATUS "Fluxion ${PROJECT_VERSION}")
message(STATUS "Ultra Mode: ${FLUXION_ENABLE_ULTRA}")
message(STATUS "Author: Saket Gangulakunti")