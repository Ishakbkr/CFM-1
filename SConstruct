import os
import sys

opts = Variables()
opts.Add(EnumVariable(
    "platform",
    "Target platform",
    "windows" if sys.platform in ["win32", "cygwin"] else sys.platform,
    allowed_values=("win32", "windows", "linux", "darwin", "android")
))
opts.Add(EnumVariable(
    "target",
    "Compilation target",
    "template_debug",
    allowed_values=("template_debug", "template_release")
))
opts.Add("api_version", "Godot API version", "4.7")
opts.Add(EnumVariable("arch", "Target architecture", "x86_64", allowed_values=("x86_32", "x86_64", "arm32", "arm64", "rv64")))

# godot-cpp creates the platform-specific toolchain environment. The extension
# must be built with that same environment; creating a second default
# Environment() silently selects the host compiler (g++) for Android links.
env = SConscript("godot-cpp/SConstruct", exports=["opts"])

if env["platform"] == "win32":
    env["platform"] = "windows"

env.Append(CXXFLAGS=[
    "-std=c++23",
    "-DTYPED_METHOD_BIND",
])

env.Append(CPPPATH=[
    "src",
    "Players_Database",
    "godot-cpp/include",
    "godot-cpp/gen/include",
    "godot-cpp/include/godot_cpp"
])

sources = Glob("src/*.cpp") + Glob("Players_Database/*.cpp")

if env["platform"] == "windows":
    target_ext = ".dll"
    env.Append(LINKFLAGS=["-static", "-static-libgcc", "-static-libstdc++"])
elif env["platform"] == "darwin":
    target_ext = ".dylib"
else:
    target_ext = ".so"

target_path = (
    f"demo/bin/libfootball."
    f"{env['platform']}.{env['target']}.{env['arch']}{target_ext}"
)

library = env.SharedLibrary(
    target=target_path,
    source=sources
)

Default(library)
