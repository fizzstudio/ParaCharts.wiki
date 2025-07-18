# The `NavMap`

The data layer of every chart instance has a `_navMap` property, of type `NavMap`. The nav-map describes a space comprised of interlinked discrete points called `NavNode`s that the user can move between using the keyboard. Each node can correspond to zero or more datapoint views, which will become visited when the user navigates to the node.

Each `NavNode` has a type, currently one of `top`, `series`, `chord`, or `datapoint`.

`NavNode`s get organized into `NavLayer`s, which in turn are all stored in the `NavMap`. Each `NavLayer` has a name, and a cursor, pointing to the current node for that layer.

## Directional links
`NavNode`s can have up to 6 directional links, pointing either to other `NavNode`s or `NavLayer`s: 
- `up` 
- `down` 
- `left` 
- `right` 
- `in` 
- `out`

These directions correspond to keyboard hotkeys allowing the user to navigate the chart, by default the arrow keys, and `Shift-Up/Down` for `out` and `in`.

Typically, `up`, `down`, `left`, and `right` are intended for navigation within a layer (which is the case for normal line and bar charts), with `in` and `out` being reserved for moving between layers for chart types with a hierarchical structure (at present, only pastry charts, and only in a very basic way).

## Creating the `NavMap`
The data layer calls `_createNavMap()` to create its nav-map instance. By default, this only creates a single layer, called `root`, containing a single node of type `top` (the chart landing). Subclasses can override `_createNavMap()` to create additional layers and nodes as desired.

`XYChart` overrides this method to create a map that mimics the classic view-based navigation style:
- The chart landing, series landings, and series datapoints are all linked horizontally into a single chain as follows: `chart_landing` <-> `series_0` <-> `series_0_point_0` <-> `series_0_point_1` <-> ... `series_0_point_N-1` <-> `series_1` ...
- Vertical links are created between series landings and "cousin" datapoints in adjacent series.
- `chord` landings are created for each x-value, and are linked vertically to the highest and lowest datapoints at that value; adjacent chord landings are also linked horizontally.

This final item replaces the classic Chord Mode feature. The `c` hotkey now simply jumps the user to the nearest chord landing; the chord mode toggle setting and checkbox have been removed (although they could be restored).

For stacked bar charts, a chord landing plays the role of a stack landing.

Radial charts implement a very basic multi-layered navigation space. `RadialChart` overrides `_createNavMap()` to add a `slices` layer, which contains nodes for each slice, linked into a ring. Each slice node is connected to the `root` layer (containing the chart landing) both vertically and along the "depth" `in`/`out` axis. This allows the user to move between the slices and chart landing without forgetting the last slice they navigated to (thanks to the layer's cursor).

## Responding to navigation events
For convenience, the current `NavNode` is also stored in the `ParaStore`, allowing changes to it to be observed and responded to.
The data layer does so by implementing the `storeDidChange()` method and watching for changes to the `navNode` property. It then makes visitation announcements and produces sonification output depending on the type of node navigated to.

## Navigation vs focus
The nav-map is entirely orthogonal to the focus mechanism. At present, navigating to a `NavNode` does NOT set the view focus on any datapoint view referenced by the node. This is a key difference in behavior from the previous navigation mechanism. Currently, view focus plays no role in navigating the chart.


