# Artifact Syntax

**`<>`** required argument<br />
**`[]`** optional argument (flag)<br />
**`[][]`** an array argument with values separated by commas like `w20,10,5`<br />
**`pattern`** a WorldEdit or Fawe pattern like `50%air,50%1`, `#simplex[10][3,3:1,1]` or just a single block id<br />

# Artifact Commands

* [/art rock](#art-rock-pattern)
* [/art pipe](#art-pipe-pattern)

***

## `/art oct <size> <height> <pattern>`

#### Description:
Creates an octagonal shape with the specified size and height.
#### Parameters:
* `<size>` - Specifies the length of the straight sides in blocks.
* `<height>` - Specifies the number of layers along the y-axis in blocks.
* `<pattern>` - The kind of blocks to build with.
#### Example:
![2020-11-25_03 04 03](https://user-images.githubusercontent.com/28312674/100215741-b0144500-2f11-11eb-9036-c0539abe736a.png)

## `/art rock <pattern>`
#### Permission:
`artifact.rocktool`
#### Description:
Binds the rock tool to the current main hand item.
#### Flags:
* **`[s]`** *stack* -
* **`[w]`** *width* -
* **`[dim]`** *dimension* -
* **`[rngMin]`** *minimum range* -
* **`[rngMax]`** *maximum range* -
* **`[wf]`** *wireframe* -
* **`[h]`** *hollow* -
* **`[shape]`** *shape* -
* **`[rx]`** *horizontal rotation* -
* **`[ry]`** *vertical rotation* -
* **`[yoff]`** *vertical offset* -
* **`[type]`** *type* -

***

## `/art pipe <pattern>`
#### Permission:
`artifact.pipe`
#### Description:
Extrudes a circular shape along the current curve.
#### Flags:
* **`[w][]`** *width* - defines one or more widths separated by comma
* **`[r][]`** *rotation* - defines one or more rotations (in degrees) separated by comma
* **`[wf]`** *wireframe* - extrudes the shape as wireframe model
* **`[h]`** *hollow* - extrudes the shape as hollow body
* **`[points]`** *points* - places only the edge points of the extruded shape
* **`[res]`** *resolution* - determines the resolution of the current curve (distance between the segments)
* **`[rs]`** *rotationsegments* - determines the number of circle segments (shape to extrude)

Example: `rs3` → Triangle<br />
Example: `rs4` → Quad<br />
Example: `rs8` → Octagon<br />
etc.

**Example:**<br />
**`/art pipe 251 w10,30,10 rs4 r0,360 res20 wf`**<br /><br />
![](https://raw.githubusercontent.com/SimonAtelier/SimonAtelier.github.io/master/images/pipe_example_1.png)<br />

**Example:**<br />
**`/art pipe 251 w30,10,30 res10 wf`**<br /><br />
![](https://raw.githubusercontent.com/SimonAtelier/SimonAtelier.github.io/master/images/pipe_example_2.png)<br />

**Example:**<br />
**`/art pipe 251 w30,10,30 rs3 r0,360 res10`**<br /><br />
![](https://raw.githubusercontent.com/SimonAtelier/SimonAtelier.github.io/master/images/pipe_example_3.png)<br />

**Example:**<br />
**`/art pipe 251 w10,0 res0.3`**<br /><br />
![](https://raw.githubusercontent.com/SimonAtelier/SimonAtelier.github.io/master/images/pipe_example_4.png)<br />

***