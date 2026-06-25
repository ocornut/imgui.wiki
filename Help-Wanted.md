Currently looking for help with those things.
<br>**This is absolutely not a complete list** (there a millions of other things to do, see [Issues](https://github.com/ocornut/imgui/issues) and [docs/TODO.txt](https://github.com/ocornut/imgui/blob/master/docs/TODO.txt)), those are merely some suggestions of things I am particularly struggling with before I may not have the hardware or expertise. If you are motivated and want to help this project and the community there is almost certainly a spot for you :)

## Funding
- If your company uses Dear ImGui, see [[Funding]] and please reach out.

## Platform/Renderer Backends

**2026: Dear ImGui needs maintainers for Vulkan, OSX, Metal, Android backends as well as many Linux related issues.**
<BR>There are many outstanding open issues and pull requests that are difficult for me to review.
<BR>It tends to be easier to open issues and PR than to merge quality, well understood, maximally compatible, optimal solutions.

- [Open Issues/PRs related to OSX and Metal](https://github.com/ocornut/imgui/issues?q=state%3Aopen%20label%3Aosx%2Fios).
- [Open Issues/PRs related to Vulkan](https://github.com/ocornut/imgui/issues?q=state%3Aopen%20label%3Avulkan).
- [Open Issues/PRs related to Android](https://github.com/ocornut/imgui/issues?q=android).
- [Open Isuses/PRs related to Linux](https://github.com/ocornut/imgui/issues?q=state%3Aopen%20label%3Alinux%2Fbsd).

Standard backends are for many the gateway to access Dear ImGui. Each backend have thousands of users and use cases.

Important prerequisite to be a helpful regular contributor:
- Need to be sitting on the right side of [the Dunning-Kruger Effect peak](https://www.editage.com/insights/the-dunning-kruger-effect-uncovering-the-concept-with-examples).
- Need to be careful about user experience, support for varying API versions, potential API breakage, coding style.
- Each change to a backend should raise many questions. If a change doesn't raise a question, there's probably something that you have not considered or investigated. It is ok to not know. It is better to state what you don't know rather than be overly confident.
- Need to be able to explain to me how/why different features are used and needed, which needs dedicated support vs which can safely cohabit with existing features or can be implemented within existing constraints.
- You can learn all those things. All I am asking is to be careful and take time to do things and explains them clearly. If you are not careful, then the number of open PR grows even more. The goal is to reduce that number; you can help reduce it by creating confidence and quality comments/contributions.
- You don't need to ask permission to start helping.

**Documentation/Wiki**
- The wiki generally needs improvements.

**Community**
- Helping to answer some [GitHub issues/threads](https://github.com/ocornut/imgui/issues).

**Multi-Viewport**
- Viewport: The multi-viewport feature needs users/testers to move forward! (see [#1542](https://github.com/ocornut/imgui/issues/1542), available in `docking` branch`). 
- Viewport: In particular, Linux/OSX have issues and need some work from volunteers. See [#2117](https://github.com/ocornut/imgui/issues/2117).

**External Language Bindings**
- Many language bindings are not kept up to date (see [Language Bindings](https://github.com/ocornut/imgui/wiki/Bindings))
- Considering switching bindings to use the [dear_bindings](https://github.com/dearimgui/dear_bindings) or [cimgui](https://github.com/cimgui/cimgui) generated data so users of your framework/language can stay up to date without manual intervention.