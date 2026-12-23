_(We had to turn off wiki editing, see [Home](Home) for details. you may post small edit requests in [#9292](https://github.com/ocornut/imgui/issues/9292))_

## Index

- [Binding Generators](#binding-generators)
- [Language Bindings](#language-bindings) (C, C#, Rust, Zig & many more)
- [Framework/Engine Backends](#frameworkengine-backends) ([Unreal Engine](#unreal-engine), [Unity](#unity), [Godot](#godot) and many more)
- [Software Renderers/Rasterizers](#Software-RenderersRasterizers)
- [Miscellaneous](#Miscellaneous)
- [Ports, Rewrites, Clones](#ports-rewrites-clones)

## Binding Generators & C Bindings

### dear_bindings

https://github.com/dearimgui/dear_bindings (2021-2026)
<BR>Dear Bindings generates a C API for Dear ImGui, and metadata so other languages can easily generate their own bindings on top.
<BR>Can parse imgui.h, imgui_internal.h etc. and generate neatly decorated C versions (full comments, alignment).

### cimgui

https://github.com/cimgui/cimgui (2015-2026)
<BR>Output C API + output metadata (see `generator/output/` folder) which can be used to automatically generate other bindings.
<BR>**(Important: if your generator uses cimgui with imgui_internal.h parsing: both imgui.h and imgui_internal.h contents are output in the same file! PLEASE use the "location" metadata to detect internal contents and expose them differently to your users (e.g. separate namespace). Please do not expose internal contents to your users without them knowing about it!)**

### litgen
https://pthom.github.io/litgen (2022-2026)
<BR>litgen is an automatic bindings generator from C++ to Python. It emits binary bindings and preserves the original documentation in a python stub (comparable to a C header file): compare [imgui.h](https://github.com/ocornut/imgui/blob/master/imgui.h) to its [python translation](https://github.com/pthom/imgui_bundle/blob/main/bindings/imgui_bundle/imgui/__init__.pyi). It can produce bindings for Dear ImGui and other libraries. It is used to maintain up to date bindings inside Dear ImGui Bundle ([link](https://github.com/pthom/imgui_bundle)).

----

## Language Bindings

Note: those bindings may be more or less maintained, more or less close to the spirit of original API. People who create language bindings sometimes haven't used the C++ API themselves. Dear ImGui was designed for C++ and some of the subtleties may be lost in translation with other languages. If your language supports it, I would suggest replicating the function overloading and default parameters used in the original, else the API may be harder to use. In doubt, always check the original C++ version first!

Now on to the list...

### Beef

- **imgui-beef**: auto-generated Beef wrapper library for Dear ImGui<br>https://github.com/RogueMacro/imgui-beef

### C

- **cimgui**: auto-generated c-api wrapper for Dear ImGui <br>\*\***(metadata output from cimgui can be used to automatically generate other bindings**)\*\*<br>https://github.com/cimgui/cimgui
- **dear_bindings**: auto-generated c-api wrapper for Dear ImGui <br>\*\***(metadata output from dcimgui can be used to automatically generate other bindings**)\*\*<br>https://github.com/dearimgui/dear_bindings

### C#/.Net

- **ImGui.NET**: An ImGui wrapper for .NET Core <br>https://github.com/mellinoe/ImGui.NET
- **DearImGui**: imgui + implot for .NET + a controller for OpenGL (OpenTK) <br> https://github.com/aybe/DearImGui
- **Hexa.NET.ImGui**: A .NET wrapper for the Dear ImGui.<br>https://github.com/HexaEngine/Hexa.NET.ImGui
- **ImGui4NET**: Bare-metal .NET bindings for Dear ImGui<br>https://github.com/StArraySharp/ImGui4NET

### C++17

- **ImGuiWrapper**: CMakeList wrapper and C++17 RAII encapsulation for accessing Imgui

### ChaiScript

- **imgui-chaiscript**: ChaiScript bindings for ImGui <br>https://github.com/JuJuBoSc/imgui-chaiscript

### CovScript

- **covscript-imgui**: ImGui Extension for CovScript (Covariant) <br>https://github.com/covscript/covscript-imgui

### Crystal

- **crystal-imgui**: Crystal bindings to Dear ImGui<br>https://github.com/oprypin/crystal-imgui

### D

- **BindBC-ImGui**: Static & dynamic bindings to Dear ImGui, compatible with BetterC, @nogc, and nothrow.<br>https://github.com/BindBC/bindbc-imgui
- **DerelictImgui**: Dynamic bindings to cimgui for the D programming language <br>https://github.com/Extrawurst/DerelictImgui

### Go

- **cimgui-go**: Go wrapper library for "Dear ImGui" <br> https://github.com/AllenDang/cimgui-go

### Harbour

- **harbour-cimgui-sokol-starterkit**: Quite minimal Harbour language + Dear ImGui starter project<br>https://github.com/alcz/harbour-cimgui-sokol-starterkit

### Haskell

- **dear-imgui.hs**: Haskell bindings to Dear ImGui,<br>https://github.com/haskell-game/dear-imgui.hs
- **imgui-haskell**: Haskell bindings for Dear ImGui <br>https://github.com/dbousamra/imgui-haskell

### Haxe

- **linc_imgui**: binding for imgui (Haxe/hxcpp) <br>https://github.com/Aidan63/linc_imgui
- **hlimgui**: [Heaps](https://heaps.io/) game engine binding for Dear ImGui <br>https://github.com/haddock7/hlimgui

### Jank

- **jank-imgui**: Demonstrates calling the C++ imgui library from jank <br>https://github.com/kylc/jank-imgui

### Java

- **jimgui**: Pure Java binding for dear imgui <br>https://github.com/ice1000/jimgui
- **imgui-java**: JNI based binding for Dear ImGui<br>https://github.com/SpaiR/imgui-java

### JavaScript

- **imgui-js**: JavaScript bindings for Dear ImGui using Emscripten and TypeScript <br>https://github.com/flyover/imgui-js + also see [web demo](https://flyover.github.io/imgui-js/example/)
- **jsimgui** JavaScript bindings for Dear ImGui <br>https://jsr.io/@mori2003/jsimgui

### Julia

- **CImGui.jl**: Julia wrapper for cimgui <br>https://github.com/JuliaImGui/CImGui.jl

### Kotlin

- **kotlin-imgui**: Kotlin bindings for Dear ImGui<br>https://github.com/Dominaezzz/kotlin-imgui

### Lobster

- **imgui.lobster**: <br>http://strlen.com/lobster/

### Lua

- **LuaJIT-ImGui**: LuaJIT ffi binding for imgui and implementations <br>https://github.com/sonoro1234/LuaJIT-ImGui
- **imgui_lua_bindings**: imgui bindings for lua (also see LÖVE binding) <br> https://github.com/casssoft/imgui_lua_bindings (unmaintained) <br>https://github.com/megumumpkin/imgui_lua_bindings (fork, 2022)<br>https://github.com/BrunoLevy/imgui_lua_bindings_gomgen (fork, 2026)
- **lua-ffi-bindings**: FFI bindings for LuaJIT <br>https://github.com/thenumbernine/lua-ffi-bindings
- **sol2_imgui_bindings**: ImGui bindings for Sol2 <br>https://github.com/MSeys/sol2_ImGui_Bindings
- **Gideros_ImGui**: ImGui bindings for Gideros Studio <br>https://github.com/MultiPain/Gideros_ImGui
- **ImGuiLuaGen**: Dear ImGUI <> LuaJIT-FFI wrapper generator <br>https://github.com/BeamNG/ImGuiLuaGen

### MoonBit

- **moonbit-community/imgui**: Native MoonBit bindings for Dear ImGui<br>https://github.com/moonbit-community/imgui

### Nim

- **nim-imgui**: cimgui bindings for Nim <br>https://github.com/nimgl/imgui
- **imguin**: Dear Imgui / CImGui, ImPlot/CImPlot wrapper for Nim language<br>https://github.com/dinau/imguin

### Odin

- **odin-imgui**: Odin binding for Dear ImGui <br>https://gitlab.com/L-4/odin-imgui
- **imgui-odin-backends**: A custom backend for 'Dear ImGui' written in Odin <br>https://github.com/alektron/imgui-odin-backends

### Pascal 

- **imgui-pas**: pascal bindings for imgui <br>https://github.com/dpethes/imgui-pas

### PureBasic

- **pb-cimgui**: PureBasic interface to CImGui Wrapper <br>https://github.com/hippyau/pb-cimgui

### Python

- **Dear ImGui Bundle**: autogenerated bindings and stubs for ImGui (as well as ImPlot, ImGuizmo, node-editor, etc.)<br>https://github.com/pthom/imgui_bundle (2022-2026)
- **slimgui**: Python Dear ImGui bindings<br>https://pypi.org/project/slimgui/ (2026)
- **pyimgui**: Cython-based Python bindings for dear imgui <br>https://github.com/swistakm/pyimgui (2016-2023)
- **Bimpy**: Bundled imgui for python <br>https://github.com/podgorskiy/bimpy (2020)
- **Ogre-imgui**: <br> https://github.com/OGRECave/ogre-imgui (2016-2019)
- **deargui**: Python bindings for dear imgui, generated with clang and pybind11 <br>https://github.com/cammm/deargui (2018)
- **CyImGui**: Python bindings for ImGui using Cython. (obsolete) <br>https://github.com/chromy/cyimgui (2015)
- Also see **DearPyGui** below for a RM-style framework.

### ReaScript

- **ReaImGui**: ReaScript binding and REAPER backend for Dear ImGui<br>https://forum.cockos.com/showthread.php?t=250419

### Ruby 

- **ruby-imgui**: Yet another ImGui wrapper for Ruby <br>https://github.com/vaiorabbit/ruby-imgui

### Rust

- **imgui-rs**: Rust bindings for ImGui <br>https://github.com/imgui-rs/imgui-rs 
- **dear-imgui-rs**: Rust bindings ecosystem for Dear ImGui, with docking, WGPU/GL backends, and rich set of extensions (ImPlot, ImPlot3D, ImGuizmo, ImNodes & more).<br>https://github.com/Latias94/dear-imgui-rs
- **imgui-rust**: Alternative (personal) imgui rust bindings <br>https://github.com/nsf/imgui-rust
- **ImStrv** Patch Branch [features/string_view](https://github.com/ocornut/imgui/tree/features/string_view) to use string-range more commonly instead of zero-terminated strings.<br>https://github.com/ocornut/imgui/pull/3038
- **rust-imgui-opengl-renderer** <br>https://github.com/michaelfairley/rust-imgui-opengl-renderer
- **easy-imgui-rs**: Rust crates to build full GUI applications. <br>https://github.com/rodrigorc/easy-imgui-rs

### Swift

- **SwiftGui**: an experimental API inspired by SwiftUI declarative code, using Dear ImGui and running on OSX and iOS.<br>https://github.com/erickjung/SwiftGUI
- **SwiftImGui**: Swift wrapper around Dear imgui for macOS, iOS and linux<br>https://github.com/ctreffs/SwiftImGui
- **Swift-imgui**: Dear ImGui Swift Wrapper API for macOS and iOS <br>https://github.com/mnmly/Swift-imgui

### Zig
- **zig-gamedev/zgui**: Zig build package and bindings for imgui and and optional extras. <br> https://github.com/zig-gamedev/zgui
- **Zig-ImGui**: Zig bindings for ocornut/imgui, generated using cimgui/cimgui <br> https://github.com/SpexGuy/Zig-ImGui
- **zig-imgui**: ImGui bindings for Zig, generated using dear bindings <br> https://github.com/pdoane/zig-imgui
- **zig_workbench**<br>https://github.com/DarknessFX/zig_workbench

## Framework/Engine Backends

Main repository include examples for DirectX9, DirectX10, DirectX11, DirectX12, Metal, OpenGL2/3, Vulkan, SDL_Renderer, iOS, WebGPU, using frameworks such as GLFW, SDL2, Win32, GLUT, Android, OSX/Cocoa, QNX Screen, Allegro. See [examples/](https://github.com/ocornut/imgui/tree/master/examples) and [BACKENDS.md](https://github.com/ocornut/imgui/blob/master/docs/BACKENDS.md) for details.

### AGS / Adventure Game Studio
- **agsimgui**: https://github.com/ericoporto/agsimgui

### Amethyst
- **amethyst-imgui**: https://github.com/amethyst/amethyst-imgui

### bgfx
- **bgfx**: https://github.com/bkaradzic/bgfx/tree/master/examples/common/imgui

### Blender
- **BlenderImgui**: https://github.com/eliemichel/BlenderImgui

### Bonsai
- **Bonsai.ImGui**: https://bonsai-rx.org/imgui/

### bsf
- **bsfimgui**: https://github.com/pgruenbacher/bsfImgui 

### Cinder
- **Cinder-ImGui**: https://github.com/cinder/Cinder/blob/master/include/cinder/CinderImGui.h

### Cocos2d-x
- **imguix**: https://github.com/c0i/imguix
- **cocos2dx-imgui**: https://github.com/Mjarkiew/cocos2dx-imgui, https://github.com/Xrysnow/cocos2d-x-imgui and [#551](https://github.com/ocornut/imgui/issues/551)
- **ImGui for axmol**: https://github.com/axmolengine/axmol/tree/dev/extensions/ImGui

### Defold
- **extension-imgui**: https://github.com/defold/extension-imgui

### Diligent Engine
- **DiligentTools**: [DiligentTools](https://github.com/DiligentGraphics/DiligentTools/blob/master/Imgui/src/ImGuiImplDiligent.cpp), [example](https://github.com/DiligentGraphics/DiligentSamples/tree/master/Samples/ImguiDemo)

### DirectX7
- **D3D7Imgui**: https://github.com/AndenDev/D3D7Imgui

### Dreamcast
- **Custom backend**: https://bsky.app/profile/eliasdaler.bsky.social/post/3mv3j2n4mtc2s

### Ebiten
- **ebiten-imgui**: https://github.com/gabstv/ebiten-imgui

### Flexium
- **FlexGUI**: https://github.com/DXsmiley/FlexGUI

### GLEQ
- Event processing: [#3034](https://github.com/ocornut/imgui/issues/3034)

### GML / GameMaker Studio 2
- **ImGuiGML**: https://marketplace.yoyogames.com/assets/6221/imguigml
- **Lookout**: https://glebtsereteli.itch.io/lookout
- Dear ImGui seems integrated in recent versions of GameMaker Studio.

### Godot
- **imgui-godot**: https://github.com/pkdawson/imgui-godot
- **godot-dear-imgui**: https://github.com/Blackdrop-Interactive-AB/godot-dear-imgui
- **shatadev's dear-imgui-godot**: https://store.godotengine.org/asset/shatadev/dear-imgui-godot/

### GTK3 + OpenGL3
- **imgui_impl_gtk3**: Unmerged PR: [#2032](https://github.com/ocornut/imgui/pull/2032)

### HydraEngine
- **HEImGui**: https://github.com/johmani/HEImGui

### Irrlicht Engine
- **IrrIMGUI**: https://github.com/Armmegon/Irrlicht-ImGui

### JUCE
- **imgui_juce**: https://github.com/Krasjet/imgui_juce

### LÖVE+LUA
- **love-imgui**: https://github.com/slages/love-imgui
- **love-imgui (fork)**: https://github.com/MikuAuahDark/love-imgui
- **LuaJIT-ImGui (ffi)**: https://github.com/sonoro1234/LuaJIT-ImGui
- **cimgui-love (ffi)**: https://codeberg.org/apicici/cimgui-love

### Mach engine 
- **mach/imgui**: https://github.com/machlibs/imgui

### Magnum 
- **magnum-integration**: https://github.com/mosra/magnum-integration, [doc](https://doc.magnum.graphics/magnum/namespaceMagnum_1_1ImGuiIntegration.html), [example](https://doc.magnum.graphics/magnum/examples-imgui.html)

### Marmalade
- **imgui_impl_marmalade**: [backend](https://github.com/ocornut/imgui/tree/v1.85/backends) + [example](https://github.com/ocornut/imgui/tree/v1.85/examples/example_marmalade)

### Monogame
- **ImGui.NET for MonoGame**: https://github.com/roy-t/ImGui.NET

### NanoRT
- **imgui_impl_raytrace**: https://github.com/syoyo/imgui/tree/nanort/examples/raytrace_example

### nCine
- **nCine Out-of-the-box integration**: https://github.com/nCine/nCine and [example 1](https://github.com/nCine/nCine/blob/master/tests/apptest_scene.cpp), [example 2](https://github.com/nCine/nCine/blob/master/tests/apptest_simdbench.cpp)

### Nim Game Lib
- **NimGL**: https://github.com/nimgl/nimgl

### Nintendo 3DS (homebrew)
- **libctru/libcitro3d**: https://github.com/mtheall/ftpd/tree/master/source/3ds

### Nintendo Switch (homebrew)
- **libnx/libdeko3d**: https://github.com/mtheall/ftpd/tree/master/source/switch<br>https://github.com/scturtle/imgui_deko3d_example

### Nintendo Wii/Gamecube (homebrew)
- **imgui_impl_gx**: https://github.com/ocornut/imgui/pull/9597

### Nintendo Wii U (homebrew)
- **wut/GX2**: https://github.com/GaryOderNichts/imgui

### Ogre
- **ogre-imgui**: https://github.com/OGRECave/ogre-imgui

### openFrameworks
- **ofxImGui**: https://github.com/jvcleave/ofxImGui

### OpenSceneGraph/OSG
- **imgui-osg**: https://github.com/Tordan/imgui-osg and older gist: https://gist.github.com/fulezi/d2442ca7626bf270226014501357042c

### Orx
- **ImGuiOrx**: https://github.com/thegwydd/ImGuiOrx (was [#1843](https://github.com/ocornut/imgui/pull/1843))

### Photoshop
- **Recipe: Custom UI for plug-ins using Dear ImGui**: https://sonictk.github.io/ps_cpp_recipes/#recipe:customuiforplug-insusingimgui, https://github.com/sonictk/ps_cpp_recipes

### PSP
- **imgui_psp**: https://github.com/adriensalon/imgui_psp

### px_render
- **px_render_imgui.h**: https://github.com/pplux/px/blob/master/px_render_imgui.h (was [#1935](https://github.com/ocornut/imgui/pull/1935))

### raylib
- **rlImGui**: https://github.com/raylib-extras/rlImGui

### RGFW
- **imgui_imp_rgfw.h**: https://github.com/ColleagueRiley/imgui_imp_rgfw.h

### Qt
- **imgui-qt3d**: https://github.com/alpqr/imgui-qt3d
- **QQuickItem (qrhiimgui2)**: Qt >= 6.4 https://github.com/alpqr/qrhiimgui2<br>Has a sample to integrate it in a QWindow if not using QtQuick. Supports imgui 1.87+
- **QQuickItem (qrhiimgui)**: Qt >= 6 https://github.com/alpqr/qrhiimgui<br>Has a sample to integrate it in a QWindow if not using QtQuick. _IMPORTANT: Requires a patch merged in a newer version of Qt 6 in order to use it in QML. Consider using qrhiimgui2 instead._
- **QQuickItem (imgui-qtquick)**: OpenGL only, Qt 5+: https://github.com/alpqr/imgui-qtquick
- **QOpenGLWindow (qtimgui)**: https://github.com/seanchas116/qtimgui
- **QtDirect3D**: https://github.com/giladreich/QtDirect3D
- **imguiQtui**: move existing Qt Designer forms into applications built with VulkanSceneGraph (VSG) and Dear ImGui: https://github.com/leegramling/imguiQtui

### SDL_Renderer
- ~~**imgui_sdl**: https://github.com/Tyyppi77/imgui_sdl~~
- We now have an official [imgui_impl_sdlrenderer2](https://github.com/ocornut/imgui/tree/master/backends) backend.

### SFML
- **imgui-sfml**: https://github.com/SFML/imgui-sfml

### Slang Graphics Layer
- **thread #8089**: https://github.com/ocornut/imgui/issues/8089

### Sokol
- **sokol-samples**: https://github.com/floooh/sokol-samples/blob/master/glfw/imgui-glfw.cc

### Unity

- **uimgui**: https://github.com/psydack/uimgui (2022-2024)
  - charlietran's fork: https://github.com/charlietran/uimgui (2024+)
  - yCatDev's fork: https://github.com/yCatDev/uimgui-extended (2026+)
- **dear-imgui-unity**: https://github.com/realgamessoftware/dear-imgui-unity (2020-2024)
- **ImGuiUnityEditor**: https://github.com/Skaidd/ImGuiUnityEditor (2025)
- **fugui**: https://github.com/Keksls/fugui (2026)

### Unreal Engine

See [Converging toward a principal Unreal Engine backend/binding for Dear ImGui?](https://github.com/ocornut/imgui/issues/9122). The situation with the amount of Unreal Engine backends is a bit unfortunate. Here's hoping to Epic eventually spend a little bit of time maintaining a backend that ticks all the boxes. In the meanwhile, feast yourself!

- **VesCodes/ImGui** (2023-2026) (w/ docking and multi-viewports) https://github.com/VesCodes/ImGui <-- RECOMMENDED.
- **UnrealImGui (IDI-Systems fork)** (2022-2025): https://github.com/IDI-Systems/UnrealImGui
- **Cog** (2023-2026) (w/ many ready to use tools): https://github.com/arnaud-jamin/Cog
- **Tewisscrivens/TBImGui (ImGui Toolbox)** (2026): https://github.com/Lewisscrivens/TBImGui + [TBImGuiExamples](https://github.com/Lewisscrivens/TBImGuiExamples)
- **amuTBKT/ImGuiPlugin** (2025-2026) (w/ docking and ImPlot etc.): https://github.com/amuTBKT/ImGuiPlugin
- **DFoundryFX** (2023-2026): https://github.com/DarknessFX/DFoundryFX
- **ImGui_WS** (2022-2025): https://github.com/Eragon-Brisingr/ImGui_WS
- **UnrealNetImgui** (plugin for NetImgui, 2020-2024): https://github.com/sammyfreg/UnrealNetImgui
- Also see: [Useful Extensions: Unreal Engine specific](https://github.com/ocornut/imgui/wiki/Useful-Extensions#unreal-engine-specific) for: Cog, PropertyWatcher, UnrealImGuiTools etc.
- Legacy:
  - **UnrealImGui (original)** (2017-2021): ~~https://github.com/segross/UnrealImGui~~
  - **UnrealImGui (benui-dev fork)** (2022-2023): ~~https://github.com/benui-dev/UnrealImGui~~
  - **UnrealImGuiDocker** (2023) (w/ docking and multi-viewports): ~~https://github.com/Sharundaar/UnrealImGuiDocker~~ (prefer VesCodes)
  - **UnrealEngine_ImGui** (2017): ~~https://github.com/sronsse/UnrealEngine_ImGui~~
  - **ImGui-for-Blueprints** (2022): ~~https://github.com/sleeptightAnsiC/ImGui-for-Blueprints (2022)~~

### UWP
- **imgui-uwp**: https://github.com/ahmed605/imgui-uwp, https://github.com/ocornut/imgui/pull/6579

### vtk
- **imgui-vtk**: https://github.com/trlsmax/imgui-vtk
- **vtkDearImGUIInjector**: https://github.com/jspanchu/vtkDearImGUIInjector
- **vtkImGuiAdapter**: https://github.com/phcerdan/vtkImGuiAdapter

### VulkanHpp
- **ImGui-VulkanHpp**: https://github.com/takiyu/ImGui-VulkanHpp

### VulkanSceneGraph
- **vsgImGui**: https://github.com/vsg-dev/vsgImGui

### vvvv
- **VL.ImGui**: https://github.com/vvvv/VL.StandardLibs/tree/main/VL.ImGui (shipping with vvvv out-of-the-box)

### Win32 GDI renderer
- **imgui_impl_gdi**: Unmerged PR: [#2724](https://github.com/ocornut/imgui/pull/2724)

### WxWidgets
- **wxImGuiCanvas.h**: https://github.com/ocornut/imgui/issues/1029

### Xbox 360
- **imgui-xbox360**: https://github.com/ClementDreptin/imgui-xbox360

## Software Renderers/Rasterizers

- **imgui_software_renderer** <br>https://github.com/emilk/imgui_software_renderer
- **ImFastRast** <br>https://github.com/malamanteau/ImFastRast
- **ImSoft** <br>https://github.com/LAK132/ImSoft
- **ImDuino** <br>https://github.com/LAK132/ImDuino
- **imgui_impl_gdi** <br>https://github.com/ocornut/imgui/pull/9406

PS: DirectX11 supports a software rasterizer called `D3D_DRIVER_TYPE_WARP`.

## Miscellaneous

### Retained Frameworks over Dear ImGui

- **DearPyGui** A retained framework build over Dear ImGui<BR>https://github.com/hoffstadt/DearPyGui
- **NVIDIA Omniverse Kit / ovui** <BR>https://www.nvidia.com/en-us/omniverse/<BR>https://github.com/NVIDIA-Omniverse/ovui

### API wrapping

- **ReShade** includes support for plenty of graphics API + supports creating and loading dll add-ons that can utilize ImGui by linking against imgui.h and ReShade's own API headers. While ReShade itself stays up to date with ImGui releases on the docking branch, the add-on API has been designed to handle version changes without recompilation. See [#9286](https://github.com/ocornut/imgui/issues/9286).<br>https://github.com/crosire/reshade

## Ports, Rewrites, Clones
(notable rewrites or clones, those are not supported on this repository, and are technically different projects)

### Javascript Port/Rewrite

- **imgui-njs**: imgui-njs is a manual-port / partial-rewrite of dear imgui <br>https://github.com/cannerycoders/imgui-njs

### Kotlin Port/Rewrite

- **dear jvm imgui**: full JVM port/rewrite <br>https://github.com/kotlin-graphics/imgui

### Lua Port/Rewrite

- **imgui-lua**: WIP port of Dear ImGui in pure Lua, supports games/engines that enable advanced Lua scripting such as Garry's Mod, Love2D and so on.
<br>https://github.com/GrayWolf64/imgui-lua

### Roblox Port/Rewrite

- **Iris**: Iris is an Immediate mode GUI Library for Roblox, Based on Dear ImGui <br>https://github.com/Michael-48/Iris

