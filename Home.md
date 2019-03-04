# Artifact Syntax

**`<>`** required argument<br />
**`[]`** optional argument (flag)<br />
**`[][]`** an array argument with values separated by commas like `w20,10,5`<br />
**`pattern`** a WorldEdit or Fawe pattern like `50%air,50%1`, `#simplex[10][3,3:1,1]` or just a single block id<br />

# Artifact Commands

### `/art pipe <pattern> [h] [w] [wf] [r] [rs] [points] [res]`
#### Permission:
`artifact.pipe`
#### Desc: 
Extrudes a circle along the current curve.
#### Flags:
**`[h]`** *hollow*<br />
**`[w][]`** widths<br />
**`[wf]`** wireframe<br />
**`[r][]`** rotations<br />
**`[rs]`** rotation segments<br />
**`[points]`** points<br />
**`[res]`** resolution<br />
#### Example:

### `/art build <pattern> [w] [s] [sl] [drop]`
#### Permission:
`artifact.build`
#### Desc: 
Creates a pathway along the current curve.
#### Flags:
**`[w][]`** widths<br />
**`[s]`** stack<br />
**`[sl]`** slabs<br />
**`[drop]`** drop<br />
#### Example: