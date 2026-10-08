# ImDrawList Vector Rendering Reference

⚠️ This documentation is valid for 1.93.0+ which will implement several ImDrawList improvements. The code is available for testing in the [features/drawlist_193](https://github.com/ocornut/imgui/tree/features/drawlist_193) branch. Some features and aspects of this document may not be valid for <1.93.0.
<BR>🧵 Discussion thread: [#9504](https://github.com/ocornut/imgui/issues/9504). Please open new issues to diagnose your problems!

**Also see: [[Interactive ImDrawList 1.92.9 <> 1.93 Testbed|https://www.dearimgui.com/docs/drawlist_v193/]]!**

Related: [[Pixel Perfect Anti-aliased Rendering|Pixel-Perfect-Rendering]] and [[How Anti-aliased Polyline Rendering is Implemented|Polyline-Rendering]] guides.

## Overview

The ImGui DrawList has number of methods to draw anti-aliased vector shapes.

The shapes can be divided into two categories:

- **Primitives**: `AddLineH()`, `AddLineV()`, `AddRect()`, `AddQuad()`, `AddNGon()`, `AddTriangle()`, `AddCircle()`, `AddEllipse()`.
<br>These are generally used for composing UI shapes, their default for 1px lines were to draw the line inside the shape.

- **Paths**: `AddLine()`, `AddBezierCubic()`, `AddBezierQuadratic()`, `AddPolyline()`, `AddConvexPolyFilled()`, `PathStroke()`, `PathFillConvex()`, `PathFillConcave()`.
<br>They are generally used to draw data visualizations, and other more freeform content, and many had center behavior before.

The `PathStroke()`, `PathFillConvex()`, and `PathFillConcave()` are used along with the stateful path API, which allows to build the path to be filled or storked one feature at a time.

## Quick guide to updating to 1.93.0

If you have an application featuring.

## Draw Flags (`ImDrawFlags`)

Some draw functions take draw flags as the last parameter. The flags define optional features, some of which are shape speicfic.

### Corner Rounding

Applies for `AddRect()`, `AddRectFilled()`, and `PathRect()`.

- **ImDrawFlags_RoundAll**: round all corners (default if `rounding > 0`)
- **ImDrawFlags_RoundNone**: disable rounding (default if `rounding <= 0`)
- **ImDrawFlags_RoundTopLeft**: round top-left corner
- **ImDrawFlags_RoundTopRight**: round top-right corner
- **ImDrawFlags_RoundBottomLeft**: round bottom-left corner
- **ImDrawFlags_RoundBottomRight**: round bottom-right corner

When not specified and `rounding` > 0, the default is **ImDrawFlags_RoundAll**. Use **ImDrawFlags_RoundNone** to disable rounding even if `rounding > 0` is specified. The rounding flags cam be combined to round any combination of corners.

The following common combinations are defined for convenience: **ImDrawFlags_RoundTop**, **ImDrawFlags_RoundBottom**, **ImDrawFlags_RoundLeft**, **ImDrawFlags_RoundRight**.

![Corner rounding](drawlist/rect_corner_rounding.svg)

### Stroke Position

These flags are used to position the stroke relative to the path of the shape. This makes it easier to create crisp pixel perfect renderings which scale well. These apply to all stroked shapes.

**Inside is right of the path direction**. That is, if you draw clock wise closed shape, the inside will be visually inside the shape.

- **ImDrawFlags_StrokeInside**: stroke is expanded right of the path.
- **ImDrawFlags_StrokeCenter**: stroke is expanded equally to both sides of the path.
- **ImDrawFlags_StrokeCenterBiased**: stroke is expanded to both sides, so that one side always has integer offset, odd sizes grow inside. This allows center like strokes which are pixel aligned.
- **ImDrawFlags_StrokeOutside**: stroke is expanded left of the path
- **ImDrawFlags_StrokeLegacy**: stroke position mimicks the old API behavior (may differ per function)

![Stroke positions](drawlist/stroke_pos_all.svg)

### Default Stroke Position

In order to keep the common use intuitive to use (and to help with the migration from pre 1.93 API), the default stroke position is different for the two groups of shapes.

- **Primitives**: `AddLineH()`, `AddLineV()`, `AddRect()`, `AddQuad()`, `AddNGon()`, `AddTriangle()`, `AddCircle()`, `AddEllipse()`.
<br>The default stroke position is **StrokeInside**.

- **Paths**: `AddLine()`, `AddBezierCubic()`, `AddBezierQuadratic()`, `AddPolyline()`, `PathStroke()`.
<br>The default stroke position is **StrokeCenter**.

The Default Stroke Position may be overidden by passing one of the dedicated `ImDrawFlags` value to any function.

## Stroke Options

- **ImDrawFlags_Closed**: This option closes the path by drawing a line from first to last point. Applies to `AddPolyline()`and `PathStroke()`
- **ImDrawFlags_JoinMiter**: This option chooses a fast path in the rendering and skips logic that tried to handle very sharp corners. Can be used for well behaved shapes to speed up rendering. Applies to all stroked shapes.
- **ImDrawFlags_CapSquare**: Expands the ends of an open path so that they extend hand line thickess beyond the end points. Applies to `AddPolyline()`and `PathStroke()`.
- **ImDrawFlags_AAFill**: Enable anti-aliasing for Filled shapes.
- **ImDrawFlags_AALines**: Enable anti-aliasing for Strokes.
- **ImDrawFlags_AALineEnds**: Enable anti-aliasing for Strokes Ends. Slightly slower but also smoother, and prevents aliasing and missed pixels. Applies to `AddPolyline()`and `PathStroke()`.

![Line flags](drawlist/line_flags.svg)

![Miter Only](drawlist/miter_only.svg)

### Other

- **ImDrawFlags_UseTexForRoundCorners**: Enable using textures instead of strokes to draw rounded corners/circles where possible (faster). Used by default unless 'ImFontAtlasFlags_NoBakedRoundCorners' is enabled in the font atlas.

> [!WARNING]
> 🚧 Changes in version 1.93.0: merged `ImDrawListFlags` into `ImDrawFlags`.
> - Renamed `ImDrawListFlags_AntiAliasedLines` to `ImDrawFlags_AAStrokes`.
> - Renamed `ImDrawListFlags_AntiAliasedFill` to `ImDrawFlags_AAFill`.
> - Renamed `ImDrawListFlags_AllowVtxOffset` to `ImDrawFlags_UseVtxOffset`.
> - Renamed `ImDrawListFlags_TextNoPixelSnap` to `ImDrawFlags_TextNoPixelSnap`.
> - Obsoleted `ImDrawListFlags_AntiAliasedLinesUseTex` (always used).

# Primitives

## Lines

### `AddLine(p1, p2, col, thickness, flags)`

![Line](drawlist/line_basics.svg) ![Line rasterized](drawlist/line_basics_raster.svg)

![Line horizontal](drawlist/line_horizontal.svg) ![Line horizontal rasterized](drawlist/line_horizontal_raster.svg)

Draws line from **p1** to **p2** with specified color and thickness. Default thickness is **1.0**. Default storke positon **Center**. Stroke Position and Stroke Options flags can be used.

If you need to draw a continuous line, prefer to use `AddPolyline()` or `PathStroke()` instead as they will join the lines together. For strictly horizontal or vertical lines, prefer to use `AddLineH()` and `AddLineV()`. They have additional optimizations for the cases when you are drawing pixel perfect lines.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0: removed +0.5px offset from `AddLine()` + how to switch to `AddLineH()/`AddLineV()`</b></summary>

<BR>Before: `AddLine()` used to have 0.5px offset applied to the end points. Together with no-AA line ends, the line would render as if the points were pixel center coordinates. Sometime it worked, and sometimes it did not and it was hard to reason why.

After: **the default stroke position is Center. The 0.5px offset is now removed, so `AddLine()` works the same way as a path with 2 points. Uses of `AddLine()` should be audited and any compensation for the 0.5px offset can be removed.**

There are two new functions `AddLineV()` and `AddLineH()` which should be used for drawing horizontal and vertical lines. Their default stroke position is Inside, which matched many uses of 1px lines draw using `AddLine()`. They have additional optimizations for the cases when you are drawing pixel perfect lines.

When switching from legacy AddLine() values to `AddLineV()`/`AddLineH()` you can keep mostly same inputs coordinates add `AddLineV()`/`AddLineH()` default stroke position is Inside:

- Before: `AddLine({x, y1}, {x, y2}, col)` --> use `AddLineV(x, y1, y2, col)` // Vertical line.
- Before: `AddLine({x1, y}, {x2, y}, col)` --> use `AddLineH(x1, x2, y, col)` // Horizontal line.

If you have lines that form a continuous shape use the Path functions or `AddPolyline()` instead. They will handle the joins between the lines. They both support `ImDrawFlags_Closed` which will closes the shape by creating a segment automatically between first and last point.

![Line 0](drawlist/line_0.svg)

```
A, B) AddLine({ 1,2 }, { 5,2 })
```

**Before**: 0.5px offset, no AA line ends. The start pixel is covered due to the rasterization filling rules, and the end pixel is not for same reason.

**After**: Offset is removed so the line is centered around the input coordinates. Existing uses will appear blurred since the only half of the pixels are covered.

![Line 1](drawlist/line_1.svg)

```
C) AddLine({ 1.5,2.5 }, { 5.5,2.5 })
```

**After**: If we were to add the 0.5px offset back, then then the line would look crisp as before, but the line ends were blurred, since the line covers only half a pixel on each end.

```
D) AddLine({ 1,2.5 }, { 5,2.5 })
```

**Migration**: The line should cover the pixel we want to fill fully. One way to do that is to draw horizontal lines offset by half the thickness. In this case the thickness is 1, so we offset by 0.5px.

```
E) AddLineH( {1,5}, 2)
```

**Migration**: Offsetting the lines can be tedious and a simpler way is to use the stroke offset. You can draw the line using “stroke position = inside”. Then the stroke is expanded to just one side of the line, which allows you to use nice round numbers for defining the geometry, and any integer thickness will look crisp.

</details>

----

### `AddLineH(min_x, max_x, y, col, thickness, flags)`

![Line horizontal](drawlist/lineh_basics.svg) ![Line horizontal rasterized](drawlist/lineh_basics_raster.svg)

Draws horizontal line at **y** from **min_x** to **max_x** with specified color and thickness. Default thickness is **1.0**. Default stroke positon **Inside**. Stroke Position and Stroke Options flags can be used. Prefer to use this method over the generic `AddLine()` to draw horizontal lines.

The "inside" of the shape below the line. You can think the horizontal line as the top edge of a rectangle.

Optimized rendering is used, if the horizontal line is drawn on integer coordinates, integer thickness, and the stroke offset is Inside or Outside.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

<BR>`AddLineH()` used to be implemented similarly as `AddLine()` and had the same 0.5px offset.

![LineH 0](drawlist/lineh_0.svg)

```
A, B) AddLineH( {1,5}, 2)
```

**Before**:
0.5px offset, no AA line ends. The start pixel is covered due to the rasterization filling rules, and the end pixel is not for same reason.

**After**:
The default stroke position for `AddLineH()` is **Inside**, which means that 1px lines will look the same as before, and thicker lines will grow below the specified line.

</details>

----

### `AddLineV(x, min_y, max_y, col, thickness, flags)`

![Line vertical](drawlist/linev_basics.svg) ![Line vertical rasterized](drawlist/linev_basics_raster.svg)

Draws vertical line at **x** from **max_y** to **min_x** with specified color and thickness. Default thickness is **1.0**. Default stroke positon **Inside**. Stroke Position and Stroke Options flags can be used. Prefer to use this method over the generic `AddLine()` to draw vertical lines.

The "inside" of the shape right of the line. You can think the vertical line as the left edge of a rectangle.

Optimized rendering is used, if the vertical line is drawn on integer coordinates, integer thickness, and the stroke offset is Inside or Outside.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

<BR>`AddLineV()` used to have the same 0.5px offset as AddLine(). The offset was removed.

![LineV 0](drawlist/linev_0.svg)

```
A, B) AddLineV(2, {1,5})
```

**Before**:
0.5px offset, no AA line ends
The start pixel is covered due to the rasterization filling rules, and the end pixel is not for same reason.

**After**:
The default stroke position for `AddLineV()` is **Inside**, which means that 1px lines will look the same as before, and thicker lines will grow below the specified line.

</details>

---

## Rectangles

### `AddRect(p_min, p_max, col, rounding, thickness, flags)`

![Rectangle](drawlist/rect_basics.svg) ![Rectangle rasterized](drawlist/rect_basics_raster.svg)

Draws stroked rectangle from **p_min** (top-left) to **p_max** ( bottom-right), with specified color, rounding and thickness. The default rounding is **0.0**, default thickness is **1.0**, and default stroke position is **Inside**. Corner Rounding and Stroke Position flags can be used.

The rendering code now handles corners cases robustly, like stroke thickness that would completely cover the inside of the shape will fallback to rendering to filled rectangle instead.

Corner rounding is clamped to fit inside the rectangle bounds.

Optimized rendering is used if the coordinates and thickness are integer, and rounding is small integer and stroke position is Inside or Outside.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.92.8:</b> swapped last parameters of `AddRect()`</summary>

<BR>Swapped the trailing parameters `flags` and `thickness`:

Before 1.92.8:
- `void AddRect(ImVec2 p_min, ImVec2 p_max, ImU32 col, float rounding = 0.0f, ImDrawFlags flags = 0, float thickness = 1.0f);`

After 1.92.8:
- `void AddRect(ImVec2 p_min, ImVec2 p_max, ImU32 col, float rounding = 0.0f, float thickness = 1.0f, ImDrawFlags flags = 0);`

Added inline redirection functions when `IMGUI_DISABLE_OBSOLETE_FUNCTIONS` is off. Marked the old functions are =delete when `IMGUI_DISABLE_OBSOLETE_FUNCTIONS` is on, to allow for better type-checking. Effectively the typical call site is changing from: 
- `draw_list->AddRect(p_min, p_max, color, rounding, ImDrawFlags_None, border_size);`
- to `draw_list->AddRect(p_min, p_max, color, rounding, border_size);`

Users of C++ and other languages with type-checking will be notified at compile-time of any mistakes. Users of high-level bindings or languages with no type-checking will be notified at runtime via an assert for invalid flags value. Refer to [Changelog](https://github.com/ocornut/imgui/blob/master/docs/CHANGELOG.txt) for more details.
</details>
<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

<BR>`AddRect()` used to have fixed 0.5px inset. This meant that a 1px line draw was drawn inside the shape, which works well when rendering widgets.

As the offset was fixed, thicker lines would still render with that half pixel offset, but would not stay inside the shape unless parameters were fudged.

The 0.5px offset is now removed, and the user can use the stroke position to place the stroke inside, center, outside of the shape, inside being the default.

![Rect 0](drawlist/rect_0.svg)

```
A) AddRect({ 1,1 }, { 7,7 }, 1)
B) AddRect({ 2,2 }, { 6,6 }, 2)
```

**Before**:
Fixed 0.5px offset on all thickness. This resulted blurred lines on even thicknesses.

```
C) AddRect({ 2,2 }, { 6,6 }, 2)
```

**Migration**:
By default, the stroke is placed inside the shape.
The uses of `AddRect()` that use 1px thickness will work as before.
Other uses of `AddRect()` should be reviewed to see if the intended use was to draw the stroke at center or inside of the shape.

</details>

### `AddRectFilled(p_min, p_max, col, rounding, flags)`

Draws filled rectangle from **p_min** (top-left) to **p_max** ( bottom-right), with specified color, rounding. The default rounding is **0.0**. Corner Rounding flags can be used.

Optimized rendering is used when the coordinates are integer, and rounding is small integer.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Change in version 1.93.0:</b></summary>

<BR>`AddRectFilled()` used to always draw non-rounded rectangle without anti-aliasing. Now it renders with anti-aliasing. The optimized rendering case for integer coords matches the previous non-AA rendering.

![Rect Filled 0](drawlist/rect_filled_0.svg)

```
A,B) AddRectFilled({ 1,1 }, {7,4.5} )
```

**Before**:
Non-rounded rectangles did not have anti-aliasing.

**After**:
Rectangles which are draw on non-integer coordinates are anti-aliased.


</details>

## Circles, Ellipses

### `AddCircle(center, radius, col, num_segments, thickness, flags)`

![Circle](drawlist/circle_basics.svg) ![Circle rasterized](drawlist/circle_basics_raster.svg)

Draws stroked circle at **center** using **radius**, with specified color, segment count, and thickness. 

The default segment count is **0** (calculate count automatically based on radius), thickness is **1.0**, and default stroke position is **Inside**. Stroke Position flags can be used.

The rendering code handles corners cases robustly, like stroke thickness that would completely cover the inside of the shape will fallback to rendering to filled circle instead.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Change in version 1.93.0:</b></summary>

<BR>`AddCircle()` used to have fixed 0.5px inset. This meant that a 1px line draw was drawn inside the shape.

As the offset was fixed, thicker lines would still render with that half pixel offset, but would not stay inside the shape unless parameters were fudged.

The 0.5px offset is now removed, and the user can use the stroke position to place the stroke inside, center, outside of the shape, inside being default.

</details>

----

### `AddCircleFilled(center, radius, col, num_segments)`

Draws filled circle at **center** using **radius**, with specified color.

----

### `AddEllipse(center, radius, col, rot, num_segments, thickness, flags)`

![Ellipse](drawlist/ellipse_basics.svg) ![Ellipse rasterized](drawlist/ellipse_basics_raster.svg)

Draws stroked ellipse at **center** using **radius** (separate for x, y), with specified rotation, color, segment count and thickness.

The default rotation is **0**, segment count is *0* (calculate count automatically based on radius), default thickness is **1.0**, and default stroke position is **Inside**. Stroke Position flags can be used.

Stroked ellipse drawing is more complicated than other shapes and it does not handle all degenerate inputs, like thick thickness compared to ellipse size, as well as other shapes.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

<BR>The ellipse used to have center stroke position, it is not changed inside to be consistent with other primitive shapes.

The code did not have the 0.5px offset as other primitive drawing functions, so even 1px thick ellipses may appear smaller than before.

To get the old behavior set stroke position to center.

</details>

----

### `AddEllipseFilled(center, radius, col, rot, num_segments)`

Draws filled ellipse at **center** using **radius** (separate for x, y), with specified rotation, color, and segment count.

The default rotation is *0*, segment count is *0* (calculate count automatically based on radius).

----

## Polygons

### `AddNgon(center, radius, col, num_segments, thickness, flags)`

![Regular polygon](drawlist/ngon_basics.svg) ![Regular polygon rasterized](drawlist/ngon_basics_raster.svg)

Draws stroked regular polygon centered at **center** with circumcircle **radius**, with specified color, segment count, and thickness.

The default thickness is **1.0**, and default stroke position is **Inside**. Stroke Position flags can be used.

The rendering code handles corners cases robustly, like stroke thickness that would completely cover the inside of the shape will fallback to rendering to filled ngon instead.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

<BR>`AddNGon()` used to have fixed 0.5px inset. This meant that a 1px line draw was drawn inside the shape.

As the offset was fixed, thicker lines would still render with that half pixel offset, but would not stay inside the shape unless parameters were fudged.

The 0.5px offset is now removed, and the user can use the stroke position to place the stroke inside, center, outside of the shape, inside being default.

</details>

----

### `AddNgonFilled(center, radius, col, num_segments)`

Draws filled regular polygon at **center** using circumcircle **radius**, with specified color, and segment count.

----

### `AddQuad(p1, p2, p3, p4, col, thickness, flags)`

![Quad polygon](drawlist/quad_basics.svg) ![Quad polygon rasterized](drawlist/quad_basics_raster.svg)

Draws arbitrary stroked quad (4 cornered closed polyline) described by **p1**, **p2**, **p3**, **p4**, with specified color, and thickness.

The default thickness is **1.0**, and default stroke position is **Inside**. Stroke Position flags can be used.

The points should be wound counter clockwise and should not self-intersect. Internally calls `AddPolyline()`, see the method for more information.

----

### `AddQuadFilled(p1, p2, p3, p4, col)`

Draws arbitrary filled quad (4 cornered polygon) described by **p1**, **p2**, **p3**, **p4**, with specified color.

The points should be wound counter clockwise and should not self-intersect. Internally calls `AddConvexPolyFilled()`, see the method for more information.

----

### `AddTriangle(p1, p2, p3, col, thickness, flags)`

![Triangle polygon](drawlist/triangle_basics.svg) ![Triangle polygon rasterized](drawlist/triangle_basics_raster.svg)

Draws arbitrary stroked triangle (3 cornered closed polyline) described by **p1**, **p2**, **p3**, with specified color, and thickness.

The default thickness is **1.0**, and default stroke position is **Inside**. Stroke Position flags can be used.

The points should be wound counter clockwise. Internally calls `AddPolyline()`, see the method for more information.

----

### `AddTriangleFilled(p1, p2, p3, col)`

Draws arbitrary filled triangle (3 cornered polygon) described by **p1**, **p2**, **p3**, with specified color.

The points should be wound counter clockwise. Internally calls `AddPolyline()`, see the method for more information.

----

## General Polygons

### `AddPolyline(points, num_points, col, thickness, flags)`

![Polyline](drawlist/polyline_basics.svg)

Draws stroked polyline described by **points** and **num_points**, with specified color, and thickness.

The default thickness is **1.0**, and default stroke position is **Center**. Stroke Position and Stroke Options flags can be used.

![Polyline 0](drawlist/polyline_0.svg)

The stroke expansion uses corner miter calculation, which keeps thickness along the line segments consistent. If the corner becomes too sharp, it will be bevelled to avoid long spikes at corners.

There are some robustness measures for the case where the line thickness is larger than the features being drawn to avoid long spikes in inner corners. Due to the chose algorithm, some rendering artifacts are possible when the path features are smaller than line thickness, but the artifacts should be localized. The implementation attempts to favor simple implementation and robustness over the corner case accuracy.

The rendering uses textures for ant ialiasing for all line thicknesses. This allows to use just one rendering function, and rendering is as fast on all sizes. There’s max line thickness, 32 (`IM_DRAWLIST_TEX_LINES_WIDTH_MAX`), after which the lines will start to become blurry.

----

#### Stroke Options
![Line flags](drawlist/line_flags.svg)

If drawing a closed shape, you can omit the last segment and use flag `ImDrawFlags_Closed`. This will also create correct line joins between the first and last segment.

By default, the line ends are NOT anti-aliased for performance reasons. This can be turned on with flag `ImDrawFlags_AALineEnds`.

The line ends can have square caps using flag `ImDrawFlags_CapSquare`, which will extend the line by half thickness. This can help to render widgets at various sizes.

![Miter Only](drawlist/miter_only.svg)

Shapes that do not have very sharp corners, can use `ImDrawFlags_JoinMiter` draw flag for faster rendering. When this flag is set, some safety measures are skipeed, like beveling sharp corners. A good rule of thumb is that if your shape has 90 degree or rounded corners, you should be able to use this flag.

----

#### Stroke Position

![Stroke positions](drawlist/stroke_pos.svg)

To make it easier to define and reuse the geometry for shapes, and to render shapes pixel perfect, the stroke position can be set to be inside, center, center aligned, or outside of the polyline.

For example, then the stroke position is inside, the stroke will be crips as long as the input coordinates and line thickness are integer.

**Inside is right of the path direction.** The pictures of the shapes in this document shows the inside/ outside and an arrow indicating the line direction.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.92.8:</b> swapped trailing parameters of `AddRect()`</summary>
<BR>Swapped the trailing parameters `flags` and `thickness`. See `AddRect()` section for details.
</details>

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>
<BR>The algorithm to render lines got overhauled.

![Polyline 0](drawlist/polyline_1.svg)

Previous the polyline rendering would expand the stroke along the normal at each polyline vertex. This caused inconsistent line width, which very noticeable when the polyline has sharper corners.

The line ends are now anti-aliased. This solves missing pixels at line ends and results in cleaner rendering, especially under motion.
</details>

----

### `AddConvexPolyFilled(points, num_points, col)`

![Convex poly](drawlist/convex_polygon_basics.svg)

Draws convex filled polygon described by **points** and **num_points**, with specified color.

The polygon must be wound in clock wise order, the shape must be convex and does not have self-intersections.

The rendering expands small faded fringe around the polygon for anti-aliasing. To keep the expansion robust, the polygon rendering bevels really sharp corners, and clamps long miters in inner corners. As the fringe is 1px wide, it can cause issues when trying to render long thin polygons whose smallest extent is less than 1px.

Shapes that do not have very sharp corners, can use `ImDrawFlags_JoinMiter` draw flag for faster rendering. When this flag is set, some safety measures are skipped, like beveling sharp corners. A good rule of thumb is that if your shape has 90 degree or rounded corners, you should be able to use this flag.

> [!WARNING]
> Open collapsed block below for a detailed list of changes and how to update.

<details>
<summary><b>🚧 Changes in version 1.93.0:</b></summary>

`PathFillConvex()` was improved to handle input geometry more robustly.

The rendering of sharp corners was improved. Earlier there were issues with sharp corners either creating long spikes, or messing up the adjacent edge’s anti-aliasing. Now the anti-aliasing fringe calculation is more consistent, and sharp corners get bevelled to avoid spikes.

</details>

----

### `AddConcavePolyFilled(points, num_points, col)`

![Concave poly](drawlist/concave_polygon_basics.svg)

Draws filled polygon described by **points** and **num_points**, with specified color. Stroke Options flags can be used.

The polygon must be wound in clock wise order and does not have self-intersections.

The concave polygon fill is more expensive than convex one: it has O(N^2) complexity. Provided as a convenience for the user but not used by the main library.

----

## Curves

### `AddBezierCubic(p1, p2, p3, p4, col, thickness, num_segments, flags)`

![Cubic Bezier](drawlist/bezier_cubic_basics.svg) ![Cubic Bezier rasterized](drawlist/bezier_cubic_basics_raster.svg)

Draws stroked cubic bezier curve described by **p1**, **p2**, **p3**, and **p4**, with specified color, thickness, and segment count.

The default segment count is **0** (automatic based on error tolerance), and default stroke position is **Center**. Stroke Position and Stroke Options flags can be used.

----

### `AddBezierQuadratic(p1, p2, p3, col, thickness, num_segments, flags)`

![Quadratic Bezier](drawlist/bezier_quad_basics.svg) ![Quadratic Bezier rasterized](drawlist/bezier_quad_basics_raster.svg)

Draws stroked quadratic bezier curve described by **p1**, **p2**, and **p3**, with specified color, thickness, and segment count.

The default segment count is **0** (automatic based on error tolerance), and default stroke position is **Center**. Stroke Position and Stroke Options flags can be used.

----

## Images and Gradients

----

### `AddImage(tex_ref, p_min, p_max, uv_min, uv_max, col)`

![Image](drawlist/image_basics.svg)

Draws rectangle filled with image **ref_ref** from **p_min** (top-left) to **p_max** ( bottom-right), with specified input image UV-coordinates, and color.

The default UV-coordinates are **(0,0) - (1,1)** (the whole input image).

Note: The method renders the image without anti-aliasing.

----

### `AddImageRounded(tex_ref, p_min, p_max, uv_min, uv_max, col, rounding, flags)`

![Image rounded](drawlist/image_rounded_basics.svg)

Draws rectangle filled with image **ref_ref** from **p_min** (top-left) to **p_max** ( bottom-right), with specified input image UV-coordinates, color, and rounding.

----

### `AddImageQuad(tex_ref, p1, p2, p3, p4, uv1, uv2, uv3, uv4, col)`

![Image quad](drawlist/image_quad_basics.svg)

Draws quad (4 cornered polygon) filled with image **ref_ref** described by **p1**, **p2**, **p3**, **p4**, with specified input image UV-coordinates, and color.

The points should be wound counter clockwise and should not self-intersect.

Note: The method renders the image without anti-aliasing.

----

### `AddRectFilledMultiColor(p_min, p_max, col_upr_left, col_upr_right, col_bot_right, col_bot_left)`

![Rect filled multi-color](drawlist/rect_filled_multicolor_basics.svg)

Draws filled multi-colored rectangle **p_min** (top-left) to **p_max** ( bottom-right), with specified specified colors.

Note: The method renders the image without anti-aliasing.

----

## Paths

The path rendering has stateful API which allows to stage a path one part at a time, and methods that strokes or fills the currently staged path.

**Important**: filled shapes must always use clockwise winding order! The anti-aliasing depends on it. Counter-clockwise shapes will have "inward" anti-aliasing.
So e.g. `PathArcTo(center, radius, PI * -0.5f, PI)` is ok, whereas `PathArcTo(center, radius, PI, PI * -0.5f)` won't have correct anti-aliasing when followed by `PathFillConvex()`.

### `PathClear()`

Clears the currently staged path.

### `PathLineTo(pos)`

Adds point **pos** to the currently staged path. If called on empty path, defines the start of the path.

### `PathLineToMergeDuplicate(pos)`

Adds point **pos** to the currently staged path, if the point is different than the previous one or path is empty.

### `PathArcTo(center, radius, a_min, a_max, num_segments)`

Adds arc segment to the path, centered at **center**, using **radius**, sweeping from **a_min** to **a_max**, with specified number of segments.

The angle is clockwise, 0 degrees at 3 o'clock.

The default segment count is *0* (calculate count automatically based on radius).

### `PathArcToFast(center, radius, a_min_of_12, a_max_of_12)`

Adds arc segment to the path, centered at **center**, using **radius**, sweeping from **a_min_of_12** to **a_max_of_12**.

The angle is clockwise, one of the 12 angles (0-360), 0 degrees at 3 o'clock. 

The function uses pre calculated angles, and does not call expensive sin/cos. The number of segments is calculated automatically based on radius.

### `PathEllipticalArcTo(center, radius, rot, a_min, a_max, num_segments)`

Adds elliptic arc segment at **center** using **radius** (separate for x, y), with rotation, sweeping from **a_min** to **a_max**, with specified number of segments..

The angle is clockwise, 0 degrees at 3 o'clock.

The default segment count is *0* (calculate count automatically based on radius).

### `PathBezierCubicCurveTo(p2, p3, p4, num_segments)`

Adds cubic bezier curve described by *last path point*, **p2**, **p3**, and **p4**, with specified number of segments..

The default segment count is *0* (calculate count automatically based on curvature).

### `PathBezierQuadraticCurveTo(p2, p3, num_segments)`

Adds quadratic bezier curve described by *last path point*, **p2**, and **p3**, with specified number of segments..

The default segment count is *0* (calculate count automatically based on curvature).

### `PathRect(rect_min, rect_max, rounding, flags)`

Adds rectangle from **p_min** (top-left) to **p_max** ( bottom-right), rounding.

The default rounding is **0.0**. Corner Rounding flags can be used.

Corner rounding is clamped to fit inside the rectangle bounds.


### `PathStroke(col, thickness, flags)`

Strokes the staged path using `AddPolyline()` and clears the path. See `AddPolyline()` for more information.

### `PathFillConvex(col)`

Fills the staged path using `AddConvexPolyFilled()` and clears the path. See `AddConvexPolyFilled()` for more information.

### `PathFillConcave(col)`

Fills the staged path using `AddConcavePolyFilled()` and clears the path. See `AddConcavePolyFilled()` for more information.

----

# Vertex/Index cost per Primitive

Old: up to 1.92.9
<BR>New: from 1.93.0

```
AddLine()
- Old   4 vtx,  2 tris |
- New   4 vtx,  2 tris |                   <-- Common
- New   8 vtx,  6 tris | with _AALineEnds

AddLineH(), AddLineV()
- Old   4 vtx,  2 tris |
- New   4 vtx,  2 tris | when aligned      <-- Common
- New   4 vtx,  2 tris |
- New   8 vtx,  6 tris | with _AALineEnds

AddRect()
- Old  ??              | r=0
- Old  16 vtx, 16 tris | with rounding (r=1..2)
- Old  24 vtx, 24 tris | with rounding (r=3)
- Old  32 vtx, 32 tris | with rounding (r=4..8)
- Old  40 vtx, 40 tris | with rounding (r=9..15)
- New   8 vtx,  8 tris | no rounding
- New   8 vtx,  8 tris | when aligned, no rounding               <-- Common
- New  32 vtx, 16 tris | when aligned, baked rounding (r=1..16)  <-- Common
- New  16 vtx, 16 tris | with rounding (r=1..2)
- New  24 vtx, 24 tris | with rounding (r=3)
- New  32 vtx, 32 tris | with rounding (r=4..8)
- New  40 vtx, 40 tris | with rounding (r=9..15)
- New  19 vtx, 20 tris | tiny-rounding (r=1..2)
- New  31 vtx, 32 tris | tiny-rounding (r=9..15)
(PS: baked rounding is faster than old code)

AddRectFilled()
- Old   4 vtx,  2 tris | no rounding [no AA]
- Old  16 vtx, 22 tris | with rounding (r=1..2)
- Old  24 vtx, 34 tris | with rounding (r=3)
- Old  32 vtx, 46 tris | with rounding (r=4..8)
- Old  40 vtx, 58 tris | with rounding (r=9..15)
- New   4 vtx,  2 tris | when aligned, no rounding              <-- Common
- New  16 vtx, 18 tris | when aligned, baked rounding (r=1..16) <-- Common
- New   8 vtx, 10 tris | no rounding
- New  16 vtx, 22 tris | with rounding (r=1..2)
- New  24 vtx, 34 tris | with rounding (r=3)
- New  32 vtx, 46 tris | with rounding (r=4..8)
- New  40 vtx, 58 tris | with rounding (r=9..15)

AddPolyline()
- Old: N*2 vtx, (N-1)*2 tris   | textured path, no-AA     e.g for N=6: 12 vtx, 10 tris
- Old: N*3 vtx, (N-1)*4 tris   | 1 pixel wide, AA         e.g for N=6: 18 vtx, 20 tris
- Old: N*4 vtx, (N-1)*6 tris   | Wider, AA                e.g for N=6: 24 vtx, 30 tris
- New: N*2 vtx, (N-1)*2 tris   | No bevel, closed, no-AA  e.g for N=6: 12 vtx, 10 tris
- New: N*2+4 v, (N-1)*2+4 tris | No bevel, open           e.g for N=6: 16 vtx, 14 tris
- New: N*4+4 v, (N-1)*5+4 tris | All bevels, open         e.g for N=6: 28 vtx, 29 tris (theorical max)
(PS: ImDrawFlags_JoinMiter implies no bevel. Each bevels adds +2 vtx, +3 tris)

AddBezierCubic()
AddBezierQuadratic()
- New: with _AALineEnds: adds +4 vtx, +4 tris

AddQuad(), AddTriangle()
- New: each bevel corner adds +2 vtx, +3 tris

AddCircle(), AddNgon(), AddEllipse()
- No change

AddCircleFilled(), AddNgonFilled(), AddEllipseFilled()
- No change
```
