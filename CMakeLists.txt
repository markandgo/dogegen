cmake_minimum_required(VERSION 3.23)
project(dogegen)

set(CMAKE_CXX_STANDARD 17)

add_executable(dogegen main.cpp)
target_link_libraries(dogegen d3d11 d3dcompiler dwmapi ws2_32)


if(MSVC)
    # Static VC runtime instead of CMake's default /MD, so no VC++ redistributable is needed.
    # (Debug keeps the static debug runtime; the UCRT trick below is Release-only.)
    set_property(TARGET dogegen PROPERTY
            MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

    # Whole-program optimization (/GL + /LTCG) for the optimized configs.
    set_property(TARGET dogegen PROPERTY INTERPROCEDURAL_OPTIMIZATION_RELEASE ON)
    set_property(TARGET dogegen PROPERTY INTERPROCEDURAL_OPTIMIZATION_MINSIZEREL ON)

    set(optimized "$<NOT:$<CONFIG:Debug>>")

    # /Gw: unused globals can be dropped. /GR-: no RTTI (only if the code never uses
    # dynamic_cast or typeid).
    target_compile_options(dogegen PRIVATE "$<${optimized}:/Gw;/GR->")

    # Drop unused code, merge identical functions, and take the C runtime from Windows'
    # built-in UCRT (Windows 10+) instead of linking it statically.
    target_link_options(dogegen PRIVATE "$<${optimized}:/OPT:REF;/OPT:ICF;/NODEFAULTLIB:libucrt.lib;ucrt.lib>")
endif()
