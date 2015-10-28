Welcome to the FlexFun wiki!

### ALWAYS START WITH
Set `.flexfun` in html or body or any wrapper.

Usage: `<html class="flexfun">`


#### Helper classes
##### `.[red | blue | green | yellow]`
Sets background-color. Use for distinction between elements.

Usage: `class="red"`


##### `.child-color`
Colors all first descendant children of div in 4 different colors. For distinction between many elements.

Usage: `class="child-color"`


##### `.box`
Sets element with class to `border-box`. General a good idea.

Usage: `class="box"`


##### `.text-center`
Sets alignment of text to center within container.

Usage: `class="text-center"`


#### Ratio Blocks
##### `.ratio-1-1`, `.ratio-1-2`, `.ratio-1-3`, `.ratio-2-1`, `.ratio-2-3`, .`ratio-3-1`, `.ratio-3-2`
Use this to make height in ratio with width.

Example: Set `<div>` to 400px width. Give it `.ratio-1-1` and the height will then match the the width so the box becomes 400px in height.

Example: Set `<div>` to 400px width. Give it `.ratio-1-2` and the height will become 800px. BUT setting `.ratio-2-1` instead, will give the `<div>` 200px in height.


### FlexFun & Pinterest Columns
Set container to flex or flex-inline.

`.flex-in {`
  `display: flex-inline; }`

`.flex {`
  `display: flex; }`

Instead of making flex children to from left to right, make them go from top to bottom.
Use on parent.

`.flex.flow-col {`
  `flex-direction: column; }`

Tell the content to skip a row/column when there is not more room.

`.flex.wrap {`
  `flex-wrap: wrap; }`

Tell content to go to the left side in rows. Top in columns.

`.flex.hor-start {`
  `justify-content: flex-start; }`

Tell content to center horizontal. Vertically for columns.

`.flex.hor-center {`
  `justify-content: center; }`

Tell content to go to the right side in rows. Bot in columns.

`.flex.hor-end {`
  `justify-content: flex-end; }`

Tell content to put the remaining space around and between each other.

`.flex.hor-around {`
  `justify-content: space-around; }`

Tell content to only put remaining space between each other. Not on left and right side.

`.flex.hor-between {`
  `justify-content: space-between; }`

Tell content to go the top in rows. Left in columns.

`.flex.ver-start {`
  `align-items: flex-start; }`

Tell content to center vertically for rows. Horizontal for columns.

`.flex.ver-center {`
  `align-items: center; }`

Tell content to go to bottom of rows. Right side for columns.

`.flex.ver-end {`
  `align-items: flex-end; }`

Tell the flex rows/columns(not items), to go to the beginning of flow.

`.flex.lines-start {`
  `align-content: flex-start; }`

Tell the flex rows/columns to center.

`.flex.lines-center {`
  `align-content: center; }`

Tell the flex rows/columns(not items), to go to the end of flow.

`.flex.lines-end {`
  `align-content: flex-end; }`

Tell all children to grow, sharing the same space unless else is specified.

`.flex.child-grow > *,`

Tell one child to grow up.

`.flex .grow {`
  `flex-grow: 1; }`


##### Media FlexFun
##### `$size: [xs, sm, md, lg], $width: 1-12`
Hide/show in different screen-sizes.

`.hide-{$size} {`
  `display: none; }`

`.show-{$size} {`
  `display: block; }`

Set normal width for single or first-descendant-children. Does not expand with content. 

`.col-{$size}-{$width},`
`.col-child-{$size}-{$width} > * {`
  `width: 100 / 12 * {$width}; }`

Set Flex width for single or first-descendant-children. Does expand with content, but needs flex parent.

`.flex-{$size}-{$width},`
`.flex .flex-child-{$size}-{$width} > * {`
  `flex: 0 0 100 / 12 * {$width}; }`

Make element with flex-parent grow.

`.flex .flex-grow-{$size}-{$width} {`
  `flex-grow: 1; }`

Push left or right with margins.

`.left-{$size}-{$width} {`
  `margin-left: 100 / 12 * {$width}; }`

`.right-{$size}-{$width} {`
  `margin-right: 100 / 12 * {$width}; }`

Setup an Pinterest-like column solution up. Children need 100% width. Container need max-height for Firefox so the columns can wrap automatically.

`.pint-{$size}-{$width} {`
  `column-count: {$width};`
  `column-fill: auto; }`

`.pint-{$size}-{$width}.pint-gap-{$size}-{$width} {`
  `column-gap: 5px * {$width}; }`