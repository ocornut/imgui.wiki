## Index
- [Stack recovery / Error handling](#error-handling--stack-mismatch-recovery)
- [Highlight ID Conflicts](#highlight-id-conflicts)
- [Item Picker](#item-picker)
- [Metrics/Debugger window](#metricsdebugger-window)
- [Debug Log](#debug-log)
- [Debug Configuration Flags](#debug-configuration-flags)
- [Debug Break Buttons](#debug-break-buttons)
- [ID Stack Tool](#id-stack-tool)
- [UTF-8 Encoding Viewer](#utf-8-encoding-viewer)

----

## Error Handling & Stack Mismatch recovery

![image](https://github.com/user-attachments/assets/0fc64048-2c92-4e57-b618-ad9c71308a66)

![image](https://github.com/user-attachments/assets/2c46c666-3d85-4355-b80a-730c7b748d9d)

See [[Error Handling]] page.

## Highlight ID Conflicts

Highlight and show an error message when multiple items have conflicting identifiers.
Set `io.ConfigDebugHighlightIdConflicts = true` or toggle via `Demo -> Tools -> Highlight ID Conflicts`.

![image](https://github.com/user-attachments/assets/ed30a78f-a446-4e08-a537-25a19f72f226)

The highlight and popup will only show when hovering item, due to technical/performance reason.

(with `#define IMGUI_DEBUG_HIGHLIGHT_ALL_ID_CONFLICTS` at compile-time you can enable highlighting items **before** hovering them, but this will make everything in Dear ImGui costlier/slower and should only be enabled temporarily. Active efforts will be made to prevent you from keeping this enabled.)

## Item Picker

https://github.com/ocornut/imgui/issues/2673

![image](https://github.com/ocornut/imgui/assets/8225057/ef639221-9a3c-42e0-bdd1-c6d35f9606af)

The Item Picker will allow you to pick an item with the mouse and have Dear ImGui break within the call-stack of that item. This is useful if you have large UI / codebase and you would to easily find out where some UI item is emitted. 
You can find it in _Demo>Tools>ItemPicker_* or _Metrics>Tools>Item Picker_ or expose it in your own UI by calling `ImGui::DebugStartItemPicker()`.See [#2673](https://github.com/ocornut/imgui/issues/2673) for more details.

**(*) The Item Picker shortcut from 'Demo->Tools->Item Picker' is disabled until your code set `io.ConfigDebugIsDebuggerPresent = true`. This is in order to avoid accidental use by non-debugger users. It is always available from Demo->Tools->Metrics regardless of that setting.**

![image](https://github.com/ocornut/imgui/assets/8225057/52707662-37c3-4526-a82a-1f2f1daf25dd)

![image](https://github.com/ocornut/imgui/assets/8225057/96828020-215c-4e30-879e-919fb8ea55f3)

## Metrics/Debugger window

Access the Metrics/Debugger window via `Demo->Tools->Metrics/Debugger` or by calling `ShowMetricsWindow()` from your code.

Many internal state and tools are exposed in the Metrics window. They will help you understand how Dear ImGui works, and can help you diagnose many problems.

![Metrics](https://user-images.githubusercontent.com/8225057/191290900-87c7f347-d459-4192-8894-689c11b44e65.png)

![Fonts debugging](https://user-images.githubusercontent.com/8225057/135429892-0e41ef8d-33c5-4991-bcf6-f997a0bcfd6b.png)

![debug tools](https://user-images.githubusercontent.com/8225057/174845561-ee9ba6ad-9f48-478c-944d-85334aae0af7.png)
_Some of the debug tools_

## Debug Log

Access the Debug Log window via `Demo->Tools->Debug Log` or `Metrics->Tools->Debug Log` or by calling `ShowDebugLogWindow()`. Also see [#5855](https://github.com/ocornut/imgui/issues/5855).

**Dear ImGui carefully sends categorized events which you can filter with the provided checkboxes. **You may also call IMGUI_DEBUG_LOG() to submit unfiltered events. USE WITH CAUTION, THE LAST THING YOU WANT IS TO ADD LOG SPAM IN YOUR CODEBASE.

It has options to enable logging of variety of events.
Useful e.g.:
- You have issue with focus or active id being taken away.
- You have issue with popup closing.
- You have issue with windows being undocked.
- You want to visualize submitted input events.
- You want to visualize clipper steps etc.
- etc.

![Debug Log](https://user-images.githubusercontent.com/8225057/191291345-9bf5fae2-ff0f-462a-af4c-d85aaaf36318.png)

Inside the log, if you hover an ImGuiID identifier (formatted as `0xXXXXXXXX`) it will automatically attempt to visually locate the item if the item still exists:

![image](https://user-images.githubusercontent.com/8225057/200007998-4d3066c5-50d5-4168-aeaa-2c9d514dc122.png)

If `io.ConfigDebugIsDebuggerPresent` is enabled, an additional tooltip will appear after some time:

![image](https://github.com/ocornut/imgui/assets/8225057/b4292cf6-88a9-4f27-a502-a00c38d923e3)

![image](https://github.com/ocornut/imgui/assets/8225057/a8f992a7-71dc-48c4-82da-6594ee08d65a)

## Debug Configuration Flags

![image](https://github.com/ocornut/imgui/assets/8225057/2b94e38b-e5ca-45ce-a562-ce6612c82535)

Runtime flags available in `ImGuiIO` (and exposed in Demo->Configuration):
```cpp
// Option to enable various debug tools showing buttons that will call the IM_DEBUG_BREAK() macro.
// - The Item Picker tool will be available regardless of this being enabled, in order to maximize its discoverability.
// - Requires a debugger being attached, otherwise IM_DEBUG_BREAK() options will appear to crash your application.
//   e.g. io.ConfigDebugIsDebuggerPresent = ::IsDebuggerPresent() on Win32, or refer to ImOsIsDebuggerPresent() imgui_test_engine/imgui_te_utils.cpp for a Unix compatible version).
bool ConfigDebugIsDebuggerPresent;   // = false          // Enable various tools calling IM_DEBUG_BREAK().

// Tools to detect code submitting items with conflicting/duplicate IDs
// - Code should use PushID()/PopID() in loops, or append "##xx" to same-label identifiers.
// - Empty label e.g. Button("") == same ID as parent widget/node. Use Button("##xx") instead!
// - See FAQ https://github.com/ocornut/imgui/blob/master/docs/FAQ.md#q-about-the-id-stack-system
bool ConfigDebugHighlightIdConflicts;// = true           // Highlight and show an error message when multiple items have conflicting identifiers.

// Tools to test correct Begin/End and BeginChild/EndChild behaviors.
// Presently Begin()/End() and BeginChild()/EndChild() needs to ALWAYS be called in tandem, regardless of return value of BeginXXX()
// This is inconsistent with other BeginXXX functions and create confusion for many users.
// We expect to update the API eventually. In the meanwhile we provide tools to facilitate checking user-code behavior.
bool ConfigDebugBeginReturnValueOnce; // First-time calls to Begin()/BeginChild() will return false. NEEDS TO BE SET AT APPLICATION BOOT TIME if you don't want to miss windows.
bool ConfigDebugBeginReturnValueLoop; // Some calls to Begin()/BeginChild() will return false. Will cycle through window depths then repeat. Suggested use: add "io.ConfigDebugBeginReturnValue = io.KeyShift" in your main loop then occasionally press SHIFT. Windows should be flickering while running.

// Option to deactivate io.AddFocusEvent(false) handling. May facilitate interactions with a debugger when focus loss leads to clearing inputs data.
// Backends may have other side-effects on focus loss, so this will reduce side-effects but not necessary remove all of them.
bool ConfigDebugIgnoreFocusLoss;      // Ignore io.AddFocusEvent(false), consequently not calling io.ClearInputKeys() in input processing.

// Options to audit .ini data
bool ConfigDebugIniSettings;          // Save .ini data with extra comments (particularly helpful for Docking, but makes saving slower)
```

## Debug Break Buttons

When `io.ConfigDebugIsDebuggerPresent` is enabled, various `**DebugBreak**` buttons will appears in debug tools. Clicking them will attempt to break you in debugger in the desired location:
- Request a debug break in a Begin() call.
- Request a debug break in a ItemAdd() call via debug log and hovering 0xXXXXXX identifiers.
- Request a debug break in a BeginTable() call.
- Request a debug break in a SetShortcutRouting()/Shortcut() call. [Internal]

![image](https://github.com/ocornut/imgui/assets/8225057/960de69e-3e7d-467a-b805-a30b1e78bebf)

![image](https://github.com/ocornut/imgui/assets/8225057/9e70ed99-8598-452f-95cb-3162cc50184a)

In the Debug Log you can also hover a 0xXXXXXXXX identifier and press the `Pause/Break` keyboard key to attempt to break in the ItemAdd() function for this item.

## ID Stack Tool

https://github.com/ocornut/imgui/issues/4631

```cpp
ImGui::ShowIdStackToolWindow();
```

![stack_tool_03](https://user-images.githubusercontent.com/8225057/136235657-a0ea5665-dcd1-423f-9be6-dc3f8ced8f12.png)

## UTF-8 Encoding Viewer

See https://github.com/ocornut/imgui/blob/master/docs/FONTS.md#about-utf-8-encoding

```cpp
ImGui::SeparatorText("CORRECT");
ImGui::DebugTextEncoding(u8"こんにちは");

ImGui::SeparatorText("INCORRECT");
ImGui::DebugTextEncoding("こんにちは");
```
![UTF-8 Encoding viewer](https://github.com/ocornut/imgui/assets/8225057/61c1696a-9a94-46c5-9627-cf91211111f0)

----

Also see [[Tips]] page.