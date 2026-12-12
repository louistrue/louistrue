## Louis Trümpler

I build open-source tools for buildings in the browser. Here’s a Swiss timber station you can take apart, check for missing data and drive a train through.

[**Drive the train ↗**](https://louistrue.github.io/louistrue/) · [Download IFC](https://louistrue.github.io/louistrue/assets/platform-01.ifc) · [Download IDS](https://louistrue.github.io/louistrue/assets/columns.ids)

<details name="platform">
<summary><strong>01　Rotate the station in 3D</strong></summary>

Drag to orbit the 64 parts. The layers are lifted apart so you can see under the roof. [Open the assembled frame](https://github.com/louistrue/louistrue/blob/main/assets/frame.stl).

```stl
solid Platform01
facet normal 0 -1 0
outer loop
vertex -17000 -2490 930
vertex -17000 -2490 0
vertex 17000 -2490 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17000 -2490 930
vertex -17000 -2490 930
vertex 17000 -2490 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17000 -2490 930
vertex 17000 -2490 0
vertex 17000 2230 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17000 2230 930
vertex 17000 -2490 930
vertex 17000 2230 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 17000 2230 930
vertex 17000 2230 0
vertex -17000 2230 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -17000 2230 930
vertex 17000 2230 930
vertex -17000 2230 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -17000 2230 930
vertex -17000 2230 0
vertex -17000 -2490 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -17000 -2490 930
vertex -17000 2230 930
vertex -17000 -2490 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17000 -2490 0
vertex -17000 -2490 0
vertex 17000 2230 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17000 -2490 0
vertex -17000 2230 0
vertex 17000 2230 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17000 2230 930
vertex -17000 -2490 930
vertex 17000 -2490 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17000 2230 930
vertex -17000 2230 930
vertex -17000 -2490 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5200 2230 930
vertex -5200 2230 160
vertex 14000 2230 160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 14000 2230 930
vertex -5200 2230 930
vertex 14000 2230 160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 14000 2230 930
vertex 14000 2230 160
vertex 14000 5890 160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 14000 5890 930
vertex 14000 2230 930
vertex 14000 5890 160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14000 5890 930
vertex 14000 5890 160
vertex -5200 5890 160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5200 5890 930
vertex 14000 5890 930
vertex -5200 5890 160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5200 5890 930
vertex -5200 5890 160
vertex -5200 2230 160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5200 2230 930
vertex -5200 5890 930
vertex -5200 2230 160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5200 2230 160
vertex -5200 5890 160
vertex 14000 2230 160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 14000 2230 160
vertex -5200 5890 160
vertex 14000 5890 160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14000 2230 930
vertex -5200 5890 930
vertex -5200 2230 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14000 5890 930
vertex -5200 5890 930
vertex 14000 2230 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4155 495 4260
vertex -4155 495 930
vertex -3845 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3845 495 4260
vertex -4155 495 4260
vertex -3845 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3845 495 4260
vertex -3845 495 930
vertex -3845 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3845 805 4260
vertex -3845 495 4260
vertex -3845 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3845 805 4260
vertex -3845 805 930
vertex -4155 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4155 805 4260
vertex -3845 805 4260
vertex -4155 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4155 805 4260
vertex -4155 805 930
vertex -4155 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4155 495 4260
vertex -4155 805 4260
vertex -4155 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3845 495 930
vertex -4155 495 930
vertex -3845 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4155 495 930
vertex -4155 805 930
vertex -3845 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3845 805 4260
vertex -4155 495 4260
vertex -3845 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3845 805 4260
vertex -4155 805 4260
vertex -4155 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4155 4785 4260
vertex -4155 4785 930
vertex -3845 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3845 4785 4260
vertex -4155 4785 4260
vertex -3845 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3845 4785 4260
vertex -3845 4785 930
vertex -3845 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3845 5095 4260
vertex -3845 4785 4260
vertex -3845 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3845 5095 4260
vertex -3845 5095 930
vertex -4155 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4155 5095 4260
vertex -3845 5095 4260
vertex -4155 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4155 5095 4260
vertex -4155 5095 930
vertex -4155 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4155 4785 4260
vertex -4155 5095 4260
vertex -4155 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3845 4785 930
vertex -4155 4785 930
vertex -3845 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4155 4785 930
vertex -4155 5095 930
vertex -3845 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3845 5095 4260
vertex -4155 4785 4260
vertex -3845 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3845 5095 4260
vertex -4155 5095 4260
vertex -4155 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -955 495 4260
vertex -955 495 930
vertex -645 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -645 495 4260
vertex -955 495 4260
vertex -645 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -645 495 4260
vertex -645 495 930
vertex -645 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -645 805 4260
vertex -645 495 4260
vertex -645 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -645 805 4260
vertex -645 805 930
vertex -955 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -955 805 4260
vertex -645 805 4260
vertex -955 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -955 805 4260
vertex -955 805 930
vertex -955 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -955 495 4260
vertex -955 805 4260
vertex -955 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -645 495 930
vertex -955 495 930
vertex -645 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -955 495 930
vertex -955 805 930
vertex -645 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -645 805 4260
vertex -955 495 4260
vertex -645 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -645 805 4260
vertex -955 805 4260
vertex -955 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -955 4785 4260
vertex -955 4785 930
vertex -645 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -645 4785 4260
vertex -955 4785 4260
vertex -645 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -645 4785 4260
vertex -645 4785 930
vertex -645 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -645 5095 4260
vertex -645 4785 4260
vertex -645 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -645 5095 4260
vertex -645 5095 930
vertex -955 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -955 5095 4260
vertex -645 5095 4260
vertex -955 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -955 5095 4260
vertex -955 5095 930
vertex -955 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -955 4785 4260
vertex -955 5095 4260
vertex -955 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -645 4785 930
vertex -955 4785 930
vertex -645 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -955 4785 930
vertex -955 5095 930
vertex -645 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -645 5095 4260
vertex -955 4785 4260
vertex -645 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -645 5095 4260
vertex -955 5095 4260
vertex -955 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2245 495 4260
vertex 2245 495 930
vertex 2555 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2555 495 4260
vertex 2245 495 4260
vertex 2555 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2555 495 4260
vertex 2555 495 930
vertex 2555 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2555 805 4260
vertex 2555 495 4260
vertex 2555 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2555 805 4260
vertex 2555 805 930
vertex 2245 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2245 805 4260
vertex 2555 805 4260
vertex 2245 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2245 805 4260
vertex 2245 805 930
vertex 2245 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2245 495 4260
vertex 2245 805 4260
vertex 2245 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2555 495 930
vertex 2245 495 930
vertex 2555 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2245 495 930
vertex 2245 805 930
vertex 2555 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2555 805 4260
vertex 2245 495 4260
vertex 2555 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2555 805 4260
vertex 2245 805 4260
vertex 2245 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2245 4785 4260
vertex 2245 4785 930
vertex 2555 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2555 4785 4260
vertex 2245 4785 4260
vertex 2555 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2555 4785 4260
vertex 2555 4785 930
vertex 2555 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2555 5095 4260
vertex 2555 4785 4260
vertex 2555 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2555 5095 4260
vertex 2555 5095 930
vertex 2245 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2245 5095 4260
vertex 2555 5095 4260
vertex 2245 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2245 5095 4260
vertex 2245 5095 930
vertex 2245 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2245 4785 4260
vertex 2245 5095 4260
vertex 2245 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2555 4785 930
vertex 2245 4785 930
vertex 2555 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2245 4785 930
vertex 2245 5095 930
vertex 2555 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2555 5095 4260
vertex 2245 4785 4260
vertex 2555 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2555 5095 4260
vertex 2245 5095 4260
vertex 2245 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5445 495 4260
vertex 5445 495 930
vertex 5755 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5755 495 4260
vertex 5445 495 4260
vertex 5755 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5755 495 4260
vertex 5755 495 930
vertex 5755 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5755 805 4260
vertex 5755 495 4260
vertex 5755 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5755 805 4260
vertex 5755 805 930
vertex 5445 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5445 805 4260
vertex 5755 805 4260
vertex 5445 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5445 805 4260
vertex 5445 805 930
vertex 5445 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5445 495 4260
vertex 5445 805 4260
vertex 5445 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5755 495 930
vertex 5445 495 930
vertex 5755 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5445 495 930
vertex 5445 805 930
vertex 5755 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5755 805 4260
vertex 5445 495 4260
vertex 5755 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5755 805 4260
vertex 5445 805 4260
vertex 5445 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5445 4785 4260
vertex 5445 4785 930
vertex 5755 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5755 4785 4260
vertex 5445 4785 4260
vertex 5755 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5755 4785 4260
vertex 5755 4785 930
vertex 5755 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5755 5095 4260
vertex 5755 4785 4260
vertex 5755 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5755 5095 4260
vertex 5755 5095 930
vertex 5445 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5445 5095 4260
vertex 5755 5095 4260
vertex 5445 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5445 5095 4260
vertex 5445 5095 930
vertex 5445 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5445 4785 4260
vertex 5445 5095 4260
vertex 5445 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5755 4785 930
vertex 5445 4785 930
vertex 5755 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5445 4785 930
vertex 5445 5095 930
vertex 5755 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5755 5095 4260
vertex 5445 4785 4260
vertex 5755 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5755 5095 4260
vertex 5445 5095 4260
vertex 5445 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8645 495 4260
vertex 8645 495 930
vertex 8955 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8955 495 4260
vertex 8645 495 4260
vertex 8955 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8955 495 4260
vertex 8955 495 930
vertex 8955 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8955 805 4260
vertex 8955 495 4260
vertex 8955 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8955 805 4260
vertex 8955 805 930
vertex 8645 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8645 805 4260
vertex 8955 805 4260
vertex 8645 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8645 805 4260
vertex 8645 805 930
vertex 8645 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8645 495 4260
vertex 8645 805 4260
vertex 8645 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8955 495 930
vertex 8645 495 930
vertex 8955 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8645 495 930
vertex 8645 805 930
vertex 8955 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8955 805 4260
vertex 8645 495 4260
vertex 8955 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8955 805 4260
vertex 8645 805 4260
vertex 8645 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8645 4785 4260
vertex 8645 4785 930
vertex 8955 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8955 4785 4260
vertex 8645 4785 4260
vertex 8955 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8955 4785 4260
vertex 8955 4785 930
vertex 8955 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8955 5095 4260
vertex 8955 4785 4260
vertex 8955 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8955 5095 4260
vertex 8955 5095 930
vertex 8645 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8645 5095 4260
vertex 8955 5095 4260
vertex 8645 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8645 5095 4260
vertex 8645 5095 930
vertex 8645 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8645 4785 4260
vertex 8645 5095 4260
vertex 8645 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8955 4785 930
vertex 8645 4785 930
vertex 8955 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8645 4785 930
vertex 8645 5095 930
vertex 8955 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8955 5095 4260
vertex 8645 4785 4260
vertex 8955 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8955 5095 4260
vertex 8645 5095 4260
vertex 8645 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11845 495 4260
vertex 11845 495 930
vertex 12155 495 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12155 495 4260
vertex 11845 495 4260
vertex 12155 495 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12155 495 4260
vertex 12155 495 930
vertex 12155 805 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12155 805 4260
vertex 12155 495 4260
vertex 12155 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12155 805 4260
vertex 12155 805 930
vertex 11845 805 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11845 805 4260
vertex 12155 805 4260
vertex 11845 805 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11845 805 4260
vertex 11845 805 930
vertex 11845 495 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11845 495 4260
vertex 11845 805 4260
vertex 11845 495 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12155 495 930
vertex 11845 495 930
vertex 12155 805 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11845 495 930
vertex 11845 805 930
vertex 12155 805 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12155 805 4260
vertex 11845 495 4260
vertex 12155 495 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12155 805 4260
vertex 11845 805 4260
vertex 11845 495 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11845 4785 4260
vertex 11845 4785 930
vertex 12155 4785 930
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12155 4785 4260
vertex 11845 4785 4260
vertex 12155 4785 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12155 4785 4260
vertex 12155 4785 930
vertex 12155 5095 930
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12155 5095 4260
vertex 12155 4785 4260
vertex 12155 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12155 5095 4260
vertex 12155 5095 930
vertex 11845 5095 930
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11845 5095 4260
vertex 12155 5095 4260
vertex 11845 5095 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11845 5095 4260
vertex 11845 5095 930
vertex 11845 4785 930
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11845 4785 4260
vertex 11845 5095 4260
vertex 11845 4785 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12155 4785 930
vertex 11845 4785 930
vertex 12155 5095 930
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11845 4785 930
vertex 11845 5095 930
vertex 12155 5095 930
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12155 5095 4260
vertex 11845 4785 4260
vertex 12155 4785 4260
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12155 5095 4260
vertex 11845 5095 4260
vertex 11845 4785 4260
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4450 460 5370
vertex -4450 460 4830
vertex 12450 460 4830
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12450 460 5370
vertex -4450 460 5370
vertex 12450 460 4830
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12450 460 5370
vertex 12450 460 4830
vertex 12450 840 4830
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12450 840 5370
vertex 12450 460 5370
vertex 12450 840 4830
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12450 840 5370
vertex 12450 840 4830
vertex -4450 840 4830
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4450 840 5370
vertex 12450 840 5370
vertex -4450 840 4830
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4450 840 5370
vertex -4450 840 4830
vertex -4450 460 4830
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4450 460 5370
vertex -4450 840 5370
vertex -4450 460 4830
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12450 460 4830
vertex -4450 460 4830
vertex 12450 840 4830
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4450 460 4830
vertex -4450 840 4830
vertex 12450 840 4830
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12450 840 5370
vertex -4450 460 5370
vertex 12450 460 5370
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12450 840 5370
vertex -4450 840 5370
vertex -4450 460 5370
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4450 4750 5370
vertex -4450 4750 4830
vertex 12450 4750 4830
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12450 4750 5370
vertex -4450 4750 5370
vertex 12450 4750 4830
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12450 4750 5370
vertex 12450 4750 4830
vertex 12450 5130 4830
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12450 5130 5370
vertex 12450 4750 5370
vertex 12450 5130 4830
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12450 5130 5370
vertex 12450 5130 4830
vertex -4450 5130 4830
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4450 5130 5370
vertex 12450 5130 5370
vertex -4450 5130 4830
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4450 5130 5370
vertex -4450 5130 4830
vertex -4450 4750 4830
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4450 4750 5370
vertex -4450 5130 5370
vertex -4450 4750 4830
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12450 4750 4830
vertex -4450 4750 4830
vertex 12450 5130 4830
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4450 4750 4830
vertex -4450 5130 4830
vertex 12450 5130 4830
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12450 5130 5370
vertex -4450 4750 5370
vertex 12450 4750 5370
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12450 5130 5370
vertex -4450 5130 5370
vertex -4450 4750 5370
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4110 -1800 6580
vertex -4110 -1800 6160
vertex -3890 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3890 -1800 6580
vertex -4110 -1800 6580
vertex -3890 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3890 -1800 6580
vertex -3890 -1800 6160
vertex -3890 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3890 6400 6580
vertex -3890 -1800 6580
vertex -3890 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3890 6400 6580
vertex -3890 6400 6160
vertex -4110 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4110 6400 6580
vertex -3890 6400 6580
vertex -4110 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4110 6400 6580
vertex -4110 6400 6160
vertex -4110 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4110 -1800 6580
vertex -4110 6400 6580
vertex -4110 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3890 -1800 6160
vertex -4110 -1800 6160
vertex -3890 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4110 -1800 6160
vertex -4110 6400 6160
vertex -3890 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3890 6400 6580
vertex -4110 -1800 6580
vertex -3890 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3890 6400 6580
vertex -4110 6400 6580
vertex -4110 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2510 -1800 6580
vertex -2510 -1800 6160
vertex -2290 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2290 -1800 6580
vertex -2510 -1800 6580
vertex -2290 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2290 -1800 6580
vertex -2290 -1800 6160
vertex -2290 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2290 6400 6580
vertex -2290 -1800 6580
vertex -2290 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2290 6400 6580
vertex -2290 6400 6160
vertex -2510 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2510 6400 6580
vertex -2290 6400 6580
vertex -2510 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2510 6400 6580
vertex -2510 6400 6160
vertex -2510 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2510 -1800 6580
vertex -2510 6400 6580
vertex -2510 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2290 -1800 6160
vertex -2510 -1800 6160
vertex -2290 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2510 -1800 6160
vertex -2510 6400 6160
vertex -2290 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2290 6400 6580
vertex -2510 -1800 6580
vertex -2290 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2290 6400 6580
vertex -2510 6400 6580
vertex -2510 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -910 -1800 6580
vertex -910 -1800 6160
vertex -690 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -690 -1800 6580
vertex -910 -1800 6580
vertex -690 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -690 -1800 6580
vertex -690 -1800 6160
vertex -690 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -690 6400 6580
vertex -690 -1800 6580
vertex -690 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -690 6400 6580
vertex -690 6400 6160
vertex -910 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -910 6400 6580
vertex -690 6400 6580
vertex -910 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -910 6400 6580
vertex -910 6400 6160
vertex -910 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -910 -1800 6580
vertex -910 6400 6580
vertex -910 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -690 -1800 6160
vertex -910 -1800 6160
vertex -690 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -910 -1800 6160
vertex -910 6400 6160
vertex -690 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -690 6400 6580
vertex -910 -1800 6580
vertex -690 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -690 6400 6580
vertex -910 6400 6580
vertex -910 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 690 -1800 6580
vertex 690 -1800 6160
vertex 910 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 910 -1800 6580
vertex 690 -1800 6580
vertex 910 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 910 -1800 6580
vertex 910 -1800 6160
vertex 910 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 910 6400 6580
vertex 910 -1800 6580
vertex 910 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 910 6400 6580
vertex 910 6400 6160
vertex 690 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 690 6400 6580
vertex 910 6400 6580
vertex 690 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 690 6400 6580
vertex 690 6400 6160
vertex 690 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 690 -1800 6580
vertex 690 6400 6580
vertex 690 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 910 -1800 6160
vertex 690 -1800 6160
vertex 910 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 690 -1800 6160
vertex 690 6400 6160
vertex 910 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 910 6400 6580
vertex 690 -1800 6580
vertex 910 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 910 6400 6580
vertex 690 6400 6580
vertex 690 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2290 -1800 6580
vertex 2290 -1800 6160
vertex 2510 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2510 -1800 6580
vertex 2290 -1800 6580
vertex 2510 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2510 -1800 6580
vertex 2510 -1800 6160
vertex 2510 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2510 6400 6580
vertex 2510 -1800 6580
vertex 2510 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2510 6400 6580
vertex 2510 6400 6160
vertex 2290 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2290 6400 6580
vertex 2510 6400 6580
vertex 2290 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2290 6400 6580
vertex 2290 6400 6160
vertex 2290 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2290 -1800 6580
vertex 2290 6400 6580
vertex 2290 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2510 -1800 6160
vertex 2290 -1800 6160
vertex 2510 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2290 -1800 6160
vertex 2290 6400 6160
vertex 2510 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2510 6400 6580
vertex 2290 -1800 6580
vertex 2510 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2510 6400 6580
vertex 2290 6400 6580
vertex 2290 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3890 -1800 6580
vertex 3890 -1800 6160
vertex 4110 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4110 -1800 6580
vertex 3890 -1800 6580
vertex 4110 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4110 -1800 6580
vertex 4110 -1800 6160
vertex 4110 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4110 6400 6580
vertex 4110 -1800 6580
vertex 4110 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4110 6400 6580
vertex 4110 6400 6160
vertex 3890 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3890 6400 6580
vertex 4110 6400 6580
vertex 3890 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3890 6400 6580
vertex 3890 6400 6160
vertex 3890 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3890 -1800 6580
vertex 3890 6400 6580
vertex 3890 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4110 -1800 6160
vertex 3890 -1800 6160
vertex 4110 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3890 -1800 6160
vertex 3890 6400 6160
vertex 4110 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4110 6400 6580
vertex 3890 -1800 6580
vertex 4110 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4110 6400 6580
vertex 3890 6400 6580
vertex 3890 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5490 -1800 6580
vertex 5490 -1800 6160
vertex 5710 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5710 -1800 6580
vertex 5490 -1800 6580
vertex 5710 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5710 -1800 6580
vertex 5710 -1800 6160
vertex 5710 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5710 6400 6580
vertex 5710 -1800 6580
vertex 5710 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5710 6400 6580
vertex 5710 6400 6160
vertex 5490 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5490 6400 6580
vertex 5710 6400 6580
vertex 5490 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5490 6400 6580
vertex 5490 6400 6160
vertex 5490 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5490 -1800 6580
vertex 5490 6400 6580
vertex 5490 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5710 -1800 6160
vertex 5490 -1800 6160
vertex 5710 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5490 -1800 6160
vertex 5490 6400 6160
vertex 5710 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5710 6400 6580
vertex 5490 -1800 6580
vertex 5710 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5710 6400 6580
vertex 5490 6400 6580
vertex 5490 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7090 -1800 6580
vertex 7090 -1800 6160
vertex 7310 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7310 -1800 6580
vertex 7090 -1800 6580
vertex 7310 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7310 -1800 6580
vertex 7310 -1800 6160
vertex 7310 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7310 6400 6580
vertex 7310 -1800 6580
vertex 7310 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7310 6400 6580
vertex 7310 6400 6160
vertex 7090 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7090 6400 6580
vertex 7310 6400 6580
vertex 7090 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7090 6400 6580
vertex 7090 6400 6160
vertex 7090 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7090 -1800 6580
vertex 7090 6400 6580
vertex 7090 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7310 -1800 6160
vertex 7090 -1800 6160
vertex 7310 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7090 -1800 6160
vertex 7090 6400 6160
vertex 7310 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7310 6400 6580
vertex 7090 -1800 6580
vertex 7310 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7310 6400 6580
vertex 7090 6400 6580
vertex 7090 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8690 -1800 6580
vertex 8690 -1800 6160
vertex 8910 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8910 -1800 6580
vertex 8690 -1800 6580
vertex 8910 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8910 -1800 6580
vertex 8910 -1800 6160
vertex 8910 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8910 6400 6580
vertex 8910 -1800 6580
vertex 8910 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8910 6400 6580
vertex 8910 6400 6160
vertex 8690 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8690 6400 6580
vertex 8910 6400 6580
vertex 8690 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8690 6400 6580
vertex 8690 6400 6160
vertex 8690 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8690 -1800 6580
vertex 8690 6400 6580
vertex 8690 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8910 -1800 6160
vertex 8690 -1800 6160
vertex 8910 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8690 -1800 6160
vertex 8690 6400 6160
vertex 8910 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8910 6400 6580
vertex 8690 -1800 6580
vertex 8910 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8910 6400 6580
vertex 8690 6400 6580
vertex 8690 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10290 -1800 6580
vertex 10290 -1800 6160
vertex 10510 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10510 -1800 6580
vertex 10290 -1800 6580
vertex 10510 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10510 -1800 6580
vertex 10510 -1800 6160
vertex 10510 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10510 6400 6580
vertex 10510 -1800 6580
vertex 10510 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10510 6400 6580
vertex 10510 6400 6160
vertex 10290 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10290 6400 6580
vertex 10510 6400 6580
vertex 10290 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10290 6400 6580
vertex 10290 6400 6160
vertex 10290 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10290 -1800 6580
vertex 10290 6400 6580
vertex 10290 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10510 -1800 6160
vertex 10290 -1800 6160
vertex 10510 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10290 -1800 6160
vertex 10290 6400 6160
vertex 10510 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10510 6400 6580
vertex 10290 -1800 6580
vertex 10510 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10510 6400 6580
vertex 10290 6400 6580
vertex 10290 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11890 -1800 6580
vertex 11890 -1800 6160
vertex 12110 -1800 6160
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12110 -1800 6580
vertex 11890 -1800 6580
vertex 12110 -1800 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12110 -1800 6580
vertex 12110 -1800 6160
vertex 12110 6400 6160
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12110 6400 6580
vertex 12110 -1800 6580
vertex 12110 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12110 6400 6580
vertex 12110 6400 6160
vertex 11890 6400 6160
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11890 6400 6580
vertex 12110 6400 6580
vertex 11890 6400 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11890 6400 6580
vertex 11890 6400 6160
vertex 11890 -1800 6160
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11890 -1800 6580
vertex 11890 6400 6580
vertex 11890 -1800 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12110 -1800 6160
vertex 11890 -1800 6160
vertex 12110 6400 6160
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11890 -1800 6160
vertex 11890 6400 6160
vertex 12110 6400 6160
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12110 6400 6580
vertex 11890 -1800 6580
vertex 12110 -1800 6580
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12110 6400 6580
vertex 11890 6400 6580
vertex 11890 -1800 6580
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4940 -1870 7990
vertex -4940 -1870 7780
vertex -4560 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4560 -1870 7990
vertex -4940 -1870 7990
vertex -4560 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4560 -1870 7990
vertex -4560 -1870 7780
vertex -4560 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4560 6470 7990
vertex -4560 -1870 7990
vertex -4560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4560 6470 7990
vertex -4560 6470 7780
vertex -4940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4940 6470 7990
vertex -4560 6470 7990
vertex -4940 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4940 6470 7990
vertex -4940 6470 7780
vertex -4940 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4940 -1870 7990
vertex -4940 6470 7990
vertex -4940 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4560 -1870 7780
vertex -4940 -1870 7780
vertex -4560 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4940 -1870 7780
vertex -4940 6470 7780
vertex -4560 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4560 6470 7990
vertex -4940 -1870 7990
vertex -4560 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4560 6470 7990
vertex -4940 6470 7990
vertex -4940 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4440 -1870 7990
vertex -4440 -1870 7780
vertex -4060 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4060 -1870 7990
vertex -4440 -1870 7990
vertex -4060 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4060 -1870 7990
vertex -4060 -1870 7780
vertex -4060 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4060 6470 7990
vertex -4060 -1870 7990
vertex -4060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4060 6470 7990
vertex -4060 6470 7780
vertex -4440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4440 6470 7990
vertex -4060 6470 7990
vertex -4440 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4440 6470 7990
vertex -4440 6470 7780
vertex -4440 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4440 -1870 7990
vertex -4440 6470 7990
vertex -4440 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4060 -1870 7780
vertex -4440 -1870 7780
vertex -4060 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4440 -1870 7780
vertex -4440 6470 7780
vertex -4060 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4060 6470 7990
vertex -4440 -1870 7990
vertex -4060 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4060 6470 7990
vertex -4440 6470 7990
vertex -4440 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3940 -1870 7990
vertex -3940 -1870 7780
vertex -3560 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3560 -1870 7990
vertex -3940 -1870 7990
vertex -3560 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3560 -1870 7990
vertex -3560 -1870 7780
vertex -3560 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3560 6470 7990
vertex -3560 -1870 7990
vertex -3560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3560 6470 7990
vertex -3560 6470 7780
vertex -3940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3940 6470 7990
vertex -3560 6470 7990
vertex -3940 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3940 6470 7990
vertex -3940 6470 7780
vertex -3940 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3940 -1870 7990
vertex -3940 6470 7990
vertex -3940 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3560 -1870 7780
vertex -3940 -1870 7780
vertex -3560 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3940 -1870 7780
vertex -3940 6470 7780
vertex -3560 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3560 6470 7990
vertex -3940 -1870 7990
vertex -3560 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3560 6470 7990
vertex -3940 6470 7990
vertex -3940 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3440 -1870 7990
vertex -3440 -1870 7780
vertex -3060 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3060 -1870 7990
vertex -3440 -1870 7990
vertex -3060 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3060 -1870 7990
vertex -3060 -1870 7780
vertex -3060 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3060 6470 7990
vertex -3060 -1870 7990
vertex -3060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3060 6470 7990
vertex -3060 6470 7780
vertex -3440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3440 6470 7990
vertex -3060 6470 7990
vertex -3440 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3440 6470 7990
vertex -3440 6470 7780
vertex -3440 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3440 -1870 7990
vertex -3440 6470 7990
vertex -3440 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3060 -1870 7780
vertex -3440 -1870 7780
vertex -3060 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3440 -1870 7780
vertex -3440 6470 7780
vertex -3060 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3060 6470 7990
vertex -3440 -1870 7990
vertex -3060 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3060 6470 7990
vertex -3440 6470 7990
vertex -3440 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2940 -1870 7990
vertex -2940 -1870 7780
vertex -2560 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2560 -1870 7990
vertex -2940 -1870 7990
vertex -2560 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2560 -1870 7990
vertex -2560 -1870 7780
vertex -2560 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2560 6470 7990
vertex -2560 -1870 7990
vertex -2560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2560 6470 7990
vertex -2560 6470 7780
vertex -2940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2940 6470 7990
vertex -2560 6470 7990
vertex -2940 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2940 6470 7990
vertex -2940 6470 7780
vertex -2940 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2940 -1870 7990
vertex -2940 6470 7990
vertex -2940 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2560 -1870 7780
vertex -2940 -1870 7780
vertex -2560 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2940 -1870 7780
vertex -2940 6470 7780
vertex -2560 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2560 6470 7990
vertex -2940 -1870 7990
vertex -2560 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2560 6470 7990
vertex -2940 6470 7990
vertex -2940 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2440 -1870 7990
vertex -2440 -1870 7780
vertex -2060 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2060 -1870 7990
vertex -2440 -1870 7990
vertex -2060 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2060 -1870 7990
vertex -2060 -1870 7780
vertex -2060 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2060 6470 7990
vertex -2060 -1870 7990
vertex -2060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2060 6470 7990
vertex -2060 6470 7780
vertex -2440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2440 6470 7990
vertex -2060 6470 7990
vertex -2440 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2440 6470 7990
vertex -2440 6470 7780
vertex -2440 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2440 -1870 7990
vertex -2440 6470 7990
vertex -2440 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2060 -1870 7780
vertex -2440 -1870 7780
vertex -2060 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2440 -1870 7780
vertex -2440 6470 7780
vertex -2060 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2060 6470 7990
vertex -2440 -1870 7990
vertex -2060 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2060 6470 7990
vertex -2440 6470 7990
vertex -2440 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1940 -1870 7990
vertex -1940 -1870 7780
vertex -1560 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1560 -1870 7990
vertex -1940 -1870 7990
vertex -1560 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1560 -1870 7990
vertex -1560 -1870 7780
vertex -1560 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1560 6470 7990
vertex -1560 -1870 7990
vertex -1560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1560 6470 7990
vertex -1560 6470 7780
vertex -1940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1940 6470 7990
vertex -1560 6470 7990
vertex -1940 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1940 6470 7990
vertex -1940 6470 7780
vertex -1940 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1940 -1870 7990
vertex -1940 6470 7990
vertex -1940 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1560 -1870 7780
vertex -1940 -1870 7780
vertex -1560 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1940 -1870 7780
vertex -1940 6470 7780
vertex -1560 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1560 6470 7990
vertex -1940 -1870 7990
vertex -1560 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1560 6470 7990
vertex -1940 6470 7990
vertex -1940 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1440 -1870 7990
vertex -1440 -1870 7780
vertex -1060 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1060 -1870 7990
vertex -1440 -1870 7990
vertex -1060 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1060 -1870 7990
vertex -1060 -1870 7780
vertex -1060 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1060 6470 7990
vertex -1060 -1870 7990
vertex -1060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1060 6470 7990
vertex -1060 6470 7780
vertex -1440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1440 6470 7990
vertex -1060 6470 7990
vertex -1440 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1440 6470 7990
vertex -1440 6470 7780
vertex -1440 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1440 -1870 7990
vertex -1440 6470 7990
vertex -1440 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1060 -1870 7780
vertex -1440 -1870 7780
vertex -1060 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1440 -1870 7780
vertex -1440 6470 7780
vertex -1060 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1060 6470 7990
vertex -1440 -1870 7990
vertex -1060 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1060 6470 7990
vertex -1440 6470 7990
vertex -1440 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -940 -1870 7990
vertex -940 -1870 7780
vertex -560 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -560 -1870 7990
vertex -940 -1870 7990
vertex -560 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -560 -1870 7990
vertex -560 -1870 7780
vertex -560 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -560 6470 7990
vertex -560 -1870 7990
vertex -560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -560 6470 7990
vertex -560 6470 7780
vertex -940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -940 6470 7990
vertex -560 6470 7990
vertex -940 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -940 6470 7990
vertex -940 6470 7780
vertex -940 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -940 -1870 7990
vertex -940 6470 7990
vertex -940 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -560 -1870 7780
vertex -940 -1870 7780
vertex -560 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -940 -1870 7780
vertex -940 6470 7780
vertex -560 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -560 6470 7990
vertex -940 -1870 7990
vertex -560 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -560 6470 7990
vertex -940 6470 7990
vertex -940 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -440 -1870 7990
vertex -440 -1870 7780
vertex -60 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -60 -1870 7990
vertex -440 -1870 7990
vertex -60 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -60 -1870 7990
vertex -60 -1870 7780
vertex -60 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -60 6470 7990
vertex -60 -1870 7990
vertex -60 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -60 6470 7990
vertex -60 6470 7780
vertex -440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -440 6470 7990
vertex -60 6470 7990
vertex -440 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -440 6470 7990
vertex -440 6470 7780
vertex -440 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -440 -1870 7990
vertex -440 6470 7990
vertex -440 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -60 -1870 7780
vertex -440 -1870 7780
vertex -60 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -440 -1870 7780
vertex -440 6470 7780
vertex -60 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -60 6470 7990
vertex -440 -1870 7990
vertex -60 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -60 6470 7990
vertex -440 6470 7990
vertex -440 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 60 -1870 7990
vertex 60 -1870 7780
vertex 440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 440 -1870 7990
vertex 60 -1870 7990
vertex 440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 440 -1870 7990
vertex 440 -1870 7780
vertex 440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 440 6470 7990
vertex 440 -1870 7990
vertex 440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 440 6470 7990
vertex 440 6470 7780
vertex 60 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 60 6470 7990
vertex 440 6470 7990
vertex 60 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 60 6470 7990
vertex 60 6470 7780
vertex 60 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 60 -1870 7990
vertex 60 6470 7990
vertex 60 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 440 -1870 7780
vertex 60 -1870 7780
vertex 440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 60 -1870 7780
vertex 60 6470 7780
vertex 440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 440 6470 7990
vertex 60 -1870 7990
vertex 440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 440 6470 7990
vertex 60 6470 7990
vertex 60 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 560 -1870 7990
vertex 560 -1870 7780
vertex 940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 940 -1870 7990
vertex 560 -1870 7990
vertex 940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 940 -1870 7990
vertex 940 -1870 7780
vertex 940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 940 6470 7990
vertex 940 -1870 7990
vertex 940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 940 6470 7990
vertex 940 6470 7780
vertex 560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 560 6470 7990
vertex 940 6470 7990
vertex 560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 560 6470 7990
vertex 560 6470 7780
vertex 560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 560 -1870 7990
vertex 560 6470 7990
vertex 560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 940 -1870 7780
vertex 560 -1870 7780
vertex 940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 560 -1870 7780
vertex 560 6470 7780
vertex 940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 940 6470 7990
vertex 560 -1870 7990
vertex 940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 940 6470 7990
vertex 560 6470 7990
vertex 560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1060 -1870 7990
vertex 1060 -1870 7780
vertex 1440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1440 -1870 7990
vertex 1060 -1870 7990
vertex 1440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1440 -1870 7990
vertex 1440 -1870 7780
vertex 1440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1440 6470 7990
vertex 1440 -1870 7990
vertex 1440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1440 6470 7990
vertex 1440 6470 7780
vertex 1060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1060 6470 7990
vertex 1440 6470 7990
vertex 1060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1060 6470 7990
vertex 1060 6470 7780
vertex 1060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1060 -1870 7990
vertex 1060 6470 7990
vertex 1060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1440 -1870 7780
vertex 1060 -1870 7780
vertex 1440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1060 -1870 7780
vertex 1060 6470 7780
vertex 1440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1440 6470 7990
vertex 1060 -1870 7990
vertex 1440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1440 6470 7990
vertex 1060 6470 7990
vertex 1060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1560 -1870 7990
vertex 1560 -1870 7780
vertex 1940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1940 -1870 7990
vertex 1560 -1870 7990
vertex 1940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1940 -1870 7990
vertex 1940 -1870 7780
vertex 1940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1940 6470 7990
vertex 1940 -1870 7990
vertex 1940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1940 6470 7990
vertex 1940 6470 7780
vertex 1560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1560 6470 7990
vertex 1940 6470 7990
vertex 1560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1560 6470 7990
vertex 1560 6470 7780
vertex 1560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1560 -1870 7990
vertex 1560 6470 7990
vertex 1560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1940 -1870 7780
vertex 1560 -1870 7780
vertex 1940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1560 -1870 7780
vertex 1560 6470 7780
vertex 1940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1940 6470 7990
vertex 1560 -1870 7990
vertex 1940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1940 6470 7990
vertex 1560 6470 7990
vertex 1560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2060 -1870 7990
vertex 2060 -1870 7780
vertex 2440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2440 -1870 7990
vertex 2060 -1870 7990
vertex 2440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2440 -1870 7990
vertex 2440 -1870 7780
vertex 2440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2440 6470 7990
vertex 2440 -1870 7990
vertex 2440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2440 6470 7990
vertex 2440 6470 7780
vertex 2060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2060 6470 7990
vertex 2440 6470 7990
vertex 2060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2060 6470 7990
vertex 2060 6470 7780
vertex 2060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2060 -1870 7990
vertex 2060 6470 7990
vertex 2060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2440 -1870 7780
vertex 2060 -1870 7780
vertex 2440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2060 -1870 7780
vertex 2060 6470 7780
vertex 2440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2440 6470 7990
vertex 2060 -1870 7990
vertex 2440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2440 6470 7990
vertex 2060 6470 7990
vertex 2060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2560 -1870 7990
vertex 2560 -1870 7780
vertex 2940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2940 -1870 7990
vertex 2560 -1870 7990
vertex 2940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2940 -1870 7990
vertex 2940 -1870 7780
vertex 2940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2940 6470 7990
vertex 2940 -1870 7990
vertex 2940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2940 6470 7990
vertex 2940 6470 7780
vertex 2560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2560 6470 7990
vertex 2940 6470 7990
vertex 2560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2560 6470 7990
vertex 2560 6470 7780
vertex 2560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2560 -1870 7990
vertex 2560 6470 7990
vertex 2560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2940 -1870 7780
vertex 2560 -1870 7780
vertex 2940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2560 -1870 7780
vertex 2560 6470 7780
vertex 2940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2940 6470 7990
vertex 2560 -1870 7990
vertex 2940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2940 6470 7990
vertex 2560 6470 7990
vertex 2560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3060 -1870 7990
vertex 3060 -1870 7780
vertex 3440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3440 -1870 7990
vertex 3060 -1870 7990
vertex 3440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3440 -1870 7990
vertex 3440 -1870 7780
vertex 3440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3440 6470 7990
vertex 3440 -1870 7990
vertex 3440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3440 6470 7990
vertex 3440 6470 7780
vertex 3060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3060 6470 7990
vertex 3440 6470 7990
vertex 3060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3060 6470 7990
vertex 3060 6470 7780
vertex 3060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3060 -1870 7990
vertex 3060 6470 7990
vertex 3060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3440 -1870 7780
vertex 3060 -1870 7780
vertex 3440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3060 -1870 7780
vertex 3060 6470 7780
vertex 3440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3440 6470 7990
vertex 3060 -1870 7990
vertex 3440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3440 6470 7990
vertex 3060 6470 7990
vertex 3060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3560 -1870 7990
vertex 3560 -1870 7780
vertex 3940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3940 -1870 7990
vertex 3560 -1870 7990
vertex 3940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3940 -1870 7990
vertex 3940 -1870 7780
vertex 3940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3940 6470 7990
vertex 3940 -1870 7990
vertex 3940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3940 6470 7990
vertex 3940 6470 7780
vertex 3560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3560 6470 7990
vertex 3940 6470 7990
vertex 3560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3560 6470 7990
vertex 3560 6470 7780
vertex 3560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3560 -1870 7990
vertex 3560 6470 7990
vertex 3560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3940 -1870 7780
vertex 3560 -1870 7780
vertex 3940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3560 -1870 7780
vertex 3560 6470 7780
vertex 3940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3940 6470 7990
vertex 3560 -1870 7990
vertex 3940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3940 6470 7990
vertex 3560 6470 7990
vertex 3560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4060 -1870 7990
vertex 4060 -1870 7780
vertex 4440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4440 -1870 7990
vertex 4060 -1870 7990
vertex 4440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4440 -1870 7990
vertex 4440 -1870 7780
vertex 4440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4440 6470 7990
vertex 4440 -1870 7990
vertex 4440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4440 6470 7990
vertex 4440 6470 7780
vertex 4060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4060 6470 7990
vertex 4440 6470 7990
vertex 4060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4060 6470 7990
vertex 4060 6470 7780
vertex 4060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4060 -1870 7990
vertex 4060 6470 7990
vertex 4060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4440 -1870 7780
vertex 4060 -1870 7780
vertex 4440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4060 -1870 7780
vertex 4060 6470 7780
vertex 4440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4440 6470 7990
vertex 4060 -1870 7990
vertex 4440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4440 6470 7990
vertex 4060 6470 7990
vertex 4060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4560 -1870 7990
vertex 4560 -1870 7780
vertex 4940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4940 -1870 7990
vertex 4560 -1870 7990
vertex 4940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4940 -1870 7990
vertex 4940 -1870 7780
vertex 4940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4940 6470 7990
vertex 4940 -1870 7990
vertex 4940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4940 6470 7990
vertex 4940 6470 7780
vertex 4560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4560 6470 7990
vertex 4940 6470 7990
vertex 4560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4560 6470 7990
vertex 4560 6470 7780
vertex 4560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4560 -1870 7990
vertex 4560 6470 7990
vertex 4560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4940 -1870 7780
vertex 4560 -1870 7780
vertex 4940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4560 -1870 7780
vertex 4560 6470 7780
vertex 4940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4940 6470 7990
vertex 4560 -1870 7990
vertex 4940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4940 6470 7990
vertex 4560 6470 7990
vertex 4560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5060 -1870 7990
vertex 5060 -1870 7780
vertex 5440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5440 -1870 7990
vertex 5060 -1870 7990
vertex 5440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5440 -1870 7990
vertex 5440 -1870 7780
vertex 5440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5440 6470 7990
vertex 5440 -1870 7990
vertex 5440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5440 6470 7990
vertex 5440 6470 7780
vertex 5060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5060 6470 7990
vertex 5440 6470 7990
vertex 5060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5060 6470 7990
vertex 5060 6470 7780
vertex 5060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5060 -1870 7990
vertex 5060 6470 7990
vertex 5060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5440 -1870 7780
vertex 5060 -1870 7780
vertex 5440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5060 -1870 7780
vertex 5060 6470 7780
vertex 5440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5440 6470 7990
vertex 5060 -1870 7990
vertex 5440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5440 6470 7990
vertex 5060 6470 7990
vertex 5060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5560 -1870 7990
vertex 5560 -1870 7780
vertex 5940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5940 -1870 7990
vertex 5560 -1870 7990
vertex 5940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5940 -1870 7990
vertex 5940 -1870 7780
vertex 5940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5940 6470 7990
vertex 5940 -1870 7990
vertex 5940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5940 6470 7990
vertex 5940 6470 7780
vertex 5560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5560 6470 7990
vertex 5940 6470 7990
vertex 5560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5560 6470 7990
vertex 5560 6470 7780
vertex 5560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5560 -1870 7990
vertex 5560 6470 7990
vertex 5560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5940 -1870 7780
vertex 5560 -1870 7780
vertex 5940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5560 -1870 7780
vertex 5560 6470 7780
vertex 5940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5940 6470 7990
vertex 5560 -1870 7990
vertex 5940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5940 6470 7990
vertex 5560 6470 7990
vertex 5560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6060 -1870 7990
vertex 6060 -1870 7780
vertex 6440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6440 -1870 7990
vertex 6060 -1870 7990
vertex 6440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6440 -1870 7990
vertex 6440 -1870 7780
vertex 6440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6440 6470 7990
vertex 6440 -1870 7990
vertex 6440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6440 6470 7990
vertex 6440 6470 7780
vertex 6060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6060 6470 7990
vertex 6440 6470 7990
vertex 6060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6060 6470 7990
vertex 6060 6470 7780
vertex 6060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6060 -1870 7990
vertex 6060 6470 7990
vertex 6060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6440 -1870 7780
vertex 6060 -1870 7780
vertex 6440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6060 -1870 7780
vertex 6060 6470 7780
vertex 6440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6440 6470 7990
vertex 6060 -1870 7990
vertex 6440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6440 6470 7990
vertex 6060 6470 7990
vertex 6060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6560 -1870 7990
vertex 6560 -1870 7780
vertex 6940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6940 -1870 7990
vertex 6560 -1870 7990
vertex 6940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6940 -1870 7990
vertex 6940 -1870 7780
vertex 6940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6940 6470 7990
vertex 6940 -1870 7990
vertex 6940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6940 6470 7990
vertex 6940 6470 7780
vertex 6560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6560 6470 7990
vertex 6940 6470 7990
vertex 6560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6560 6470 7990
vertex 6560 6470 7780
vertex 6560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6560 -1870 7990
vertex 6560 6470 7990
vertex 6560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6940 -1870 7780
vertex 6560 -1870 7780
vertex 6940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6560 -1870 7780
vertex 6560 6470 7780
vertex 6940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6940 6470 7990
vertex 6560 -1870 7990
vertex 6940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6940 6470 7990
vertex 6560 6470 7990
vertex 6560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7060 -1870 7990
vertex 7060 -1870 7780
vertex 7440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7440 -1870 7990
vertex 7060 -1870 7990
vertex 7440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7440 -1870 7990
vertex 7440 -1870 7780
vertex 7440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7440 6470 7990
vertex 7440 -1870 7990
vertex 7440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7440 6470 7990
vertex 7440 6470 7780
vertex 7060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7060 6470 7990
vertex 7440 6470 7990
vertex 7060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7060 6470 7990
vertex 7060 6470 7780
vertex 7060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7060 -1870 7990
vertex 7060 6470 7990
vertex 7060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7440 -1870 7780
vertex 7060 -1870 7780
vertex 7440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7060 -1870 7780
vertex 7060 6470 7780
vertex 7440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7440 6470 7990
vertex 7060 -1870 7990
vertex 7440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7440 6470 7990
vertex 7060 6470 7990
vertex 7060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7560 -1870 7990
vertex 7560 -1870 7780
vertex 7940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7940 -1870 7990
vertex 7560 -1870 7990
vertex 7940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7940 -1870 7990
vertex 7940 -1870 7780
vertex 7940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7940 6470 7990
vertex 7940 -1870 7990
vertex 7940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7940 6470 7990
vertex 7940 6470 7780
vertex 7560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7560 6470 7990
vertex 7940 6470 7990
vertex 7560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7560 6470 7990
vertex 7560 6470 7780
vertex 7560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7560 -1870 7990
vertex 7560 6470 7990
vertex 7560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7940 -1870 7780
vertex 7560 -1870 7780
vertex 7940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7560 -1870 7780
vertex 7560 6470 7780
vertex 7940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7940 6470 7990
vertex 7560 -1870 7990
vertex 7940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7940 6470 7990
vertex 7560 6470 7990
vertex 7560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8060 -1870 7990
vertex 8060 -1870 7780
vertex 8440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8440 -1870 7990
vertex 8060 -1870 7990
vertex 8440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8440 -1870 7990
vertex 8440 -1870 7780
vertex 8440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8440 6470 7990
vertex 8440 -1870 7990
vertex 8440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8440 6470 7990
vertex 8440 6470 7780
vertex 8060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8060 6470 7990
vertex 8440 6470 7990
vertex 8060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8060 6470 7990
vertex 8060 6470 7780
vertex 8060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8060 -1870 7990
vertex 8060 6470 7990
vertex 8060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8440 -1870 7780
vertex 8060 -1870 7780
vertex 8440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8060 -1870 7780
vertex 8060 6470 7780
vertex 8440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8440 6470 7990
vertex 8060 -1870 7990
vertex 8440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8440 6470 7990
vertex 8060 6470 7990
vertex 8060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8560 -1870 7990
vertex 8560 -1870 7780
vertex 8940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8940 -1870 7990
vertex 8560 -1870 7990
vertex 8940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8940 -1870 7990
vertex 8940 -1870 7780
vertex 8940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8940 6470 7990
vertex 8940 -1870 7990
vertex 8940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8940 6470 7990
vertex 8940 6470 7780
vertex 8560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8560 6470 7990
vertex 8940 6470 7990
vertex 8560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8560 6470 7990
vertex 8560 6470 7780
vertex 8560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8560 -1870 7990
vertex 8560 6470 7990
vertex 8560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8940 -1870 7780
vertex 8560 -1870 7780
vertex 8940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8560 -1870 7780
vertex 8560 6470 7780
vertex 8940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8940 6470 7990
vertex 8560 -1870 7990
vertex 8940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8940 6470 7990
vertex 8560 6470 7990
vertex 8560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9060 -1870 7990
vertex 9060 -1870 7780
vertex 9440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9440 -1870 7990
vertex 9060 -1870 7990
vertex 9440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9440 -1870 7990
vertex 9440 -1870 7780
vertex 9440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9440 6470 7990
vertex 9440 -1870 7990
vertex 9440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9440 6470 7990
vertex 9440 6470 7780
vertex 9060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9060 6470 7990
vertex 9440 6470 7990
vertex 9060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9060 6470 7990
vertex 9060 6470 7780
vertex 9060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9060 -1870 7990
vertex 9060 6470 7990
vertex 9060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9440 -1870 7780
vertex 9060 -1870 7780
vertex 9440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9060 -1870 7780
vertex 9060 6470 7780
vertex 9440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9440 6470 7990
vertex 9060 -1870 7990
vertex 9440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9440 6470 7990
vertex 9060 6470 7990
vertex 9060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9560 -1870 7990
vertex 9560 -1870 7780
vertex 9940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9940 -1870 7990
vertex 9560 -1870 7990
vertex 9940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9940 -1870 7990
vertex 9940 -1870 7780
vertex 9940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9940 6470 7990
vertex 9940 -1870 7990
vertex 9940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9940 6470 7990
vertex 9940 6470 7780
vertex 9560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9560 6470 7990
vertex 9940 6470 7990
vertex 9560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9560 6470 7990
vertex 9560 6470 7780
vertex 9560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9560 -1870 7990
vertex 9560 6470 7990
vertex 9560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9940 -1870 7780
vertex 9560 -1870 7780
vertex 9940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9560 -1870 7780
vertex 9560 6470 7780
vertex 9940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9940 6470 7990
vertex 9560 -1870 7990
vertex 9940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9940 6470 7990
vertex 9560 6470 7990
vertex 9560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10060 -1870 7990
vertex 10060 -1870 7780
vertex 10440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10440 -1870 7990
vertex 10060 -1870 7990
vertex 10440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10440 -1870 7990
vertex 10440 -1870 7780
vertex 10440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10440 6470 7990
vertex 10440 -1870 7990
vertex 10440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10440 6470 7990
vertex 10440 6470 7780
vertex 10060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10060 6470 7990
vertex 10440 6470 7990
vertex 10060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10060 6470 7990
vertex 10060 6470 7780
vertex 10060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10060 -1870 7990
vertex 10060 6470 7990
vertex 10060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10440 -1870 7780
vertex 10060 -1870 7780
vertex 10440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10060 -1870 7780
vertex 10060 6470 7780
vertex 10440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10440 6470 7990
vertex 10060 -1870 7990
vertex 10440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10440 6470 7990
vertex 10060 6470 7990
vertex 10060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10560 -1870 7990
vertex 10560 -1870 7780
vertex 10940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10940 -1870 7990
vertex 10560 -1870 7990
vertex 10940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10940 -1870 7990
vertex 10940 -1870 7780
vertex 10940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10940 6470 7990
vertex 10940 -1870 7990
vertex 10940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10940 6470 7990
vertex 10940 6470 7780
vertex 10560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10560 6470 7990
vertex 10940 6470 7990
vertex 10560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10560 6470 7990
vertex 10560 6470 7780
vertex 10560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10560 -1870 7990
vertex 10560 6470 7990
vertex 10560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10940 -1870 7780
vertex 10560 -1870 7780
vertex 10940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10560 -1870 7780
vertex 10560 6470 7780
vertex 10940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10940 6470 7990
vertex 10560 -1870 7990
vertex 10940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10940 6470 7990
vertex 10560 6470 7990
vertex 10560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11060 -1870 7990
vertex 11060 -1870 7780
vertex 11440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11440 -1870 7990
vertex 11060 -1870 7990
vertex 11440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11440 -1870 7990
vertex 11440 -1870 7780
vertex 11440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11440 6470 7990
vertex 11440 -1870 7990
vertex 11440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11440 6470 7990
vertex 11440 6470 7780
vertex 11060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11060 6470 7990
vertex 11440 6470 7990
vertex 11060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11060 6470 7990
vertex 11060 6470 7780
vertex 11060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11060 -1870 7990
vertex 11060 6470 7990
vertex 11060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11440 -1870 7780
vertex 11060 -1870 7780
vertex 11440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11060 -1870 7780
vertex 11060 6470 7780
vertex 11440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11440 6470 7990
vertex 11060 -1870 7990
vertex 11440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11440 6470 7990
vertex 11060 6470 7990
vertex 11060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11560 -1870 7990
vertex 11560 -1870 7780
vertex 11940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11940 -1870 7990
vertex 11560 -1870 7990
vertex 11940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11940 -1870 7990
vertex 11940 -1870 7780
vertex 11940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11940 6470 7990
vertex 11940 -1870 7990
vertex 11940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11940 6470 7990
vertex 11940 6470 7780
vertex 11560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11560 6470 7990
vertex 11940 6470 7990
vertex 11560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11560 6470 7990
vertex 11560 6470 7780
vertex 11560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11560 -1870 7990
vertex 11560 6470 7990
vertex 11560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11940 -1870 7780
vertex 11560 -1870 7780
vertex 11940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11560 -1870 7780
vertex 11560 6470 7780
vertex 11940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11940 6470 7990
vertex 11560 -1870 7990
vertex 11940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11940 6470 7990
vertex 11560 6470 7990
vertex 11560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12060 -1870 7990
vertex 12060 -1870 7780
vertex 12440 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12440 -1870 7990
vertex 12060 -1870 7990
vertex 12440 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12440 -1870 7990
vertex 12440 -1870 7780
vertex 12440 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12440 6470 7990
vertex 12440 -1870 7990
vertex 12440 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12440 6470 7990
vertex 12440 6470 7780
vertex 12060 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12060 6470 7990
vertex 12440 6470 7990
vertex 12060 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12060 6470 7990
vertex 12060 6470 7780
vertex 12060 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12060 -1870 7990
vertex 12060 6470 7990
vertex 12060 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12440 -1870 7780
vertex 12060 -1870 7780
vertex 12440 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12060 -1870 7780
vertex 12060 6470 7780
vertex 12440 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12440 6470 7990
vertex 12060 -1870 7990
vertex 12440 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12440 6470 7990
vertex 12060 6470 7990
vertex 12060 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12560 -1870 7990
vertex 12560 -1870 7780
vertex 12940 -1870 7780
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12940 -1870 7990
vertex 12560 -1870 7990
vertex 12940 -1870 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12940 -1870 7990
vertex 12940 -1870 7780
vertex 12940 6470 7780
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12940 6470 7990
vertex 12940 -1870 7990
vertex 12940 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12940 6470 7990
vertex 12940 6470 7780
vertex 12560 6470 7780
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12560 6470 7990
vertex 12940 6470 7990
vertex 12560 6470 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12560 6470 7990
vertex 12560 6470 7780
vertex 12560 -1870 7780
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12560 -1870 7990
vertex 12560 6470 7990
vertex 12560 -1870 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12940 -1870 7780
vertex 12560 -1870 7780
vertex 12940 6470 7780
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12560 -1870 7780
vertex 12560 6470 7780
vertex 12940 6470 7780
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12940 6470 7990
vertex 12560 -1870 7990
vertex 12940 -1870 7990
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12940 6470 7990
vertex 12560 6470 7990
vertex 12560 -1870 7990
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5035 -1975 10041
vertex -5035 -1975 10040
vertex 13035 -1975 10040
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13035 -1975 10041
vertex -5035 -1975 10041
vertex 13035 -1975 10040
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13035 -1975 10041
vertex 13035 -1975 10040
vertex 13035 6575 10040
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13035 6575 10041
vertex 13035 -1975 10041
vertex 13035 6575 10040
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 13035 6575 10041
vertex 13035 6575 10040
vertex -5035 6575 10040
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5035 6575 10041
vertex 13035 6575 10041
vertex -5035 6575 10040
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5035 6575 10041
vertex -5035 6575 10040
vertex -5035 -1975 10040
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5035 -1975 10041
vertex -5035 6575 10041
vertex -5035 -1975 10040
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13035 -1975 10040
vertex -5035 -1975 10040
vertex 13035 6575 10040
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5035 -1975 10040
vertex -5035 6575 10040
vertex 13035 6575 10040
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13035 6575 10041
vertex -5035 -1975 10041
vertex 13035 -1975 10041
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13035 6575 10041
vertex -5035 6575 10041
vertex -5035 -1975 10041
endloop
endfacet
endsolid Platform01
```

</details>

<details name="platform">
<summary><strong>02　Lift the roof</strong> · 12 columns, 49 beams, 3 slabs</summary>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/open.png">
  <img src="./assets/lift.gif" width="100%" alt="The zinc roof lifts off the station, revealing layers of spruce beams on 12 posts.">
</picture>

The frame contains **43.07 m³ of spruce**. [IfcLCA](https://github.com/IfcLCA/IfcLCA) links quantities like these to Swiss environmental data to estimate embodied carbon.

</details>

<details name="platform" open>
<summary><strong>03　Watch the train</strong> · Platform 01</summary>

<a href="https://louistrue.github.io/louistrue/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/platform-still.png"><img src="./assets/station.gif" width="100%" alt="A red train stops at the timber station, opens its doors and heads off. Open the driving game."></picture></a>

Take the controls in [Platform 01](https://louistrue.github.io/louistrue/). Stop within two metres of each marker, or let Auto drive.

</details>

### Under the roof

- [**IFClite**](https://github.com/LTplus-AG/ifc-lite) opens, queries and edits IFC models in your browser. [Try the viewer](https://www.ifclite.com/).
- [**IDSedit**](https://github.com/louistrue/ids-flow) lets you specify that all 12 columns must be spruce. [**IFCflow**](https://github.com/louistrue/ifc-flow) lets you build visual workflows for the model.
- [**IfcLCA**](https://github.com/IfcLCA/IfcLCA) helps you find the materials responsible for a building’s embodied carbon.
- [**Last Train Home**](https://github.com/louistrue/clash-estate) turns a clash between a duct and a train into a [playable railway puzzle](https://clash-estate.vercel.app/).

[LTplus](https://www.lt.plus) · [LinkedIn](https://www.linkedin.com/in/louistrue) · [Support my work](https://buymeacoffee.com/louistrue)
