## `/art pipe <pattern>`

### alias:
**`/art p <pattern>`**

### desc: 
Extrudiert eine Kreisform entlang der aktuellen Kurve.

### flags:
**`[w]`** width legt einen oder mehrere Breiten fest, getrennt durch Komma<br />
**`[r]`** rotation legt eine oder mehrere Rotationen fest, getrennt durch Komma<br />
**`[wf]`** wireframe exdrudiert die Kreisform als Drahtgittermodell<br />
**`[h]`** hollow extrudiert die Kreisform als Hohlkörper<br />
**`[points]`** es werden lediglich die Eckpunkte der Kreisform platziert<br />
**`[res]`** resolution legt die Auflösung der aktuellen Kurve fest (Abstand der Kurvensegmente)<br />
**`[rs]`** rotationsegments legt die Anzahl der Kreissegmente fest (bezieht sich auf die zu extrudierende Grundform) <br />
Bsp: `rs3` → Dreieck<br />
Bsp: `rs4` → Quadrat<br />
Bsp: `rs8` → Oktagon usw.<br />


Die Flags **`[wf]`**, **`[h]`** und **`[points]`** überschreiben sich in der aufgeführten Reihenfolge. Wird keines der genannten Flags verwendet, dann ist die Standardeinstellung eine „solide“ Form. Werden also mehrere dieser Flags in einem Befehl verwendet, dann hat nur eines dieser entsprechend seiner Priorität Gültigkeit.<br />

**Beispiel:**<br />
**`/art pipe 251 w10,30,10 rs4 r0,360 res20 wf`**<br /><br />
![](https://i.imgur.com/bSliq1u.png)<br />

**Beispiel:**<br />
**`/art pipe 251 w30,10,30 res10 wf`**<br /><br />
![](https://i.imgur.com/XLlRwRf.png)<br />

**Beispiel:**<br />
**`/art pipe 251 w30,10,30 rs3 r0,360 res10`**<br /><br />
![](https://i.imgur.com/OF1AlVR.png)<br />

**Beispiel:**<br />
**`/art pipe 251 w10,0 res0.3`**<br /><br />
![](https://i.imgur.com/Wu7qYbC.png)<br />

