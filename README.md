I build [**IFClite**](https://github.com/LTplus-AG/ifc-lite) and other open-source tools for working with buildings in the browser. Explore this Swiss timber station.

[**Drive the train ↗**](https://louistrue.github.io/louistrue/) · [IFC model](https://louistrue.github.io/louistrue/assets/platform-01.ifc) · [IDS rule](https://louistrue.github.io/louistrue/assets/columns.ids)

<details name="platform">
<summary><strong>01　Station in 360°</strong></summary>

<a href="https://louistrue.github.io/louistrue/?view=station"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/orbit-still.png"><img src="./assets/orbit.webp" width="100%" alt="A full turn around the timber station and red train. Open the interactive model."></picture></a>

[**Open the interactive station ↗**](https://louistrue.github.io/louistrue/?view=station) · Drag to rotate, tap **Spin** or lift the roof.

</details>

<details name="platform">
<summary><strong>02　Lift the roof</strong> · 43.07 m³ of spruce</summary>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/open.png">
  <img src="./assets/lift.gif" width="100%" alt="The zinc roof lifts off the station, revealing layers of spruce beams on 12 posts.">
</picture>

The station has 12 columns, 49 beams and 3 slabs. [IfcLCA](https://github.com/IfcLCA/IfcLCA) links quantities like these to Swiss environmental data to estimate embodied carbon.

<details>
<summary>Inspect the posts and rafters · GitHub’s monochrome viewer</summary>

```stl
solid PrimaryFrame
facet normal 0 -1 0
outer loop
vertex -16.31 -3.61 6.66
vertex -16.31 -3.61 0
vertex -15.69 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -15.69 -3.61 6.66
vertex -16.31 -3.61 6.66
vertex -15.69 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.69 -3.61 6.66
vertex -15.69 -3.61 0
vertex -15.69 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.69 -2.99 6.66
vertex -15.69 -3.61 6.66
vertex -15.69 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -15.69 -2.99 6.66
vertex -15.69 -2.99 0
vertex -16.31 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -16.31 -2.99 6.66
vertex -15.69 -2.99 6.66
vertex -16.31 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.31 -2.99 6.66
vertex -16.31 -2.99 0
vertex -16.31 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.31 -3.61 6.66
vertex -16.31 -2.99 6.66
vertex -16.31 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.69 -3.61 0
vertex -16.31 -3.61 0
vertex -15.69 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.31 -3.61 0
vertex -16.31 -2.99 0
vertex -15.69 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.69 -2.99 6.66
vertex -16.31 -3.61 6.66
vertex -15.69 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.69 -2.99 6.66
vertex -16.31 -2.99 6.66
vertex -16.31 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -16.31 4.97 6.66
vertex -16.31 4.97 0
vertex -15.69 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -15.69 4.97 6.66
vertex -16.31 4.97 6.66
vertex -15.69 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.69 4.97 6.66
vertex -15.69 4.97 0
vertex -15.69 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.69 5.59 6.66
vertex -15.69 4.97 6.66
vertex -15.69 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -15.69 5.59 6.66
vertex -15.69 5.59 0
vertex -16.31 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -16.31 5.59 6.66
vertex -15.69 5.59 6.66
vertex -16.31 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.31 5.59 6.66
vertex -16.31 5.59 0
vertex -16.31 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.31 4.97 6.66
vertex -16.31 5.59 6.66
vertex -16.31 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.69 4.97 0
vertex -16.31 4.97 0
vertex -15.69 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.31 4.97 0
vertex -16.31 5.59 0
vertex -15.69 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.69 5.59 6.66
vertex -16.31 4.97 6.66
vertex -15.69 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.69 5.59 6.66
vertex -16.31 5.59 6.66
vertex -16.31 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.91 -3.61 6.66
vertex -9.91 -3.61 0
vertex -9.29 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.29 -3.61 6.66
vertex -9.91 -3.61 6.66
vertex -9.29 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.29 -3.61 6.66
vertex -9.29 -3.61 0
vertex -9.29 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.29 -2.99 6.66
vertex -9.29 -3.61 6.66
vertex -9.29 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.29 -2.99 6.66
vertex -9.29 -2.99 0
vertex -9.91 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.91 -2.99 6.66
vertex -9.29 -2.99 6.66
vertex -9.91 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.91 -2.99 6.66
vertex -9.91 -2.99 0
vertex -9.91 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.91 -3.61 6.66
vertex -9.91 -2.99 6.66
vertex -9.91 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.29 -3.61 0
vertex -9.91 -3.61 0
vertex -9.29 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.91 -3.61 0
vertex -9.91 -2.99 0
vertex -9.29 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.29 -2.99 6.66
vertex -9.91 -3.61 6.66
vertex -9.29 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.29 -2.99 6.66
vertex -9.91 -2.99 6.66
vertex -9.91 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.91 4.97 6.66
vertex -9.91 4.97 0
vertex -9.29 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.29 4.97 6.66
vertex -9.91 4.97 6.66
vertex -9.29 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.29 4.97 6.66
vertex -9.29 4.97 0
vertex -9.29 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.29 5.59 6.66
vertex -9.29 4.97 6.66
vertex -9.29 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.29 5.59 6.66
vertex -9.29 5.59 0
vertex -9.91 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.91 5.59 6.66
vertex -9.29 5.59 6.66
vertex -9.91 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.91 5.59 6.66
vertex -9.91 5.59 0
vertex -9.91 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.91 4.97 6.66
vertex -9.91 5.59 6.66
vertex -9.91 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.29 4.97 0
vertex -9.91 4.97 0
vertex -9.29 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.91 4.97 0
vertex -9.91 5.59 0
vertex -9.29 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.29 5.59 6.66
vertex -9.91 4.97 6.66
vertex -9.29 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.29 5.59 6.66
vertex -9.91 5.59 6.66
vertex -9.91 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.51 -3.61 6.66
vertex -3.51 -3.61 0
vertex -2.89 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.89 -3.61 6.66
vertex -3.51 -3.61 6.66
vertex -2.89 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.89 -3.61 6.66
vertex -2.89 -3.61 0
vertex -2.89 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.89 -2.99 6.66
vertex -2.89 -3.61 6.66
vertex -2.89 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.89 -2.99 6.66
vertex -2.89 -2.99 0
vertex -3.51 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.51 -2.99 6.66
vertex -2.89 -2.99 6.66
vertex -3.51 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.51 -2.99 6.66
vertex -3.51 -2.99 0
vertex -3.51 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.51 -3.61 6.66
vertex -3.51 -2.99 6.66
vertex -3.51 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.89 -3.61 0
vertex -3.51 -3.61 0
vertex -2.89 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.51 -3.61 0
vertex -3.51 -2.99 0
vertex -2.89 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.89 -2.99 6.66
vertex -3.51 -3.61 6.66
vertex -2.89 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.89 -2.99 6.66
vertex -3.51 -2.99 6.66
vertex -3.51 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.51 4.97 6.66
vertex -3.51 4.97 0
vertex -2.89 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.89 4.97 6.66
vertex -3.51 4.97 6.66
vertex -2.89 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.89 4.97 6.66
vertex -2.89 4.97 0
vertex -2.89 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.89 5.59 6.66
vertex -2.89 4.97 6.66
vertex -2.89 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.89 5.59 6.66
vertex -2.89 5.59 0
vertex -3.51 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.51 5.59 6.66
vertex -2.89 5.59 6.66
vertex -3.51 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.51 5.59 6.66
vertex -3.51 5.59 0
vertex -3.51 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.51 4.97 6.66
vertex -3.51 5.59 6.66
vertex -3.51 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.89 4.97 0
vertex -3.51 4.97 0
vertex -2.89 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.51 4.97 0
vertex -3.51 5.59 0
vertex -2.89 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.89 5.59 6.66
vertex -3.51 4.97 6.66
vertex -2.89 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.89 5.59 6.66
vertex -3.51 5.59 6.66
vertex -3.51 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.89 -3.61 6.66
vertex 2.89 -3.61 0
vertex 3.51 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.51 -3.61 6.66
vertex 2.89 -3.61 6.66
vertex 3.51 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.51 -3.61 6.66
vertex 3.51 -3.61 0
vertex 3.51 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.51 -2.99 6.66
vertex 3.51 -3.61 6.66
vertex 3.51 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.51 -2.99 6.66
vertex 3.51 -2.99 0
vertex 2.89 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.89 -2.99 6.66
vertex 3.51 -2.99 6.66
vertex 2.89 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.89 -2.99 6.66
vertex 2.89 -2.99 0
vertex 2.89 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.89 -3.61 6.66
vertex 2.89 -2.99 6.66
vertex 2.89 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.51 -3.61 0
vertex 2.89 -3.61 0
vertex 3.51 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.89 -3.61 0
vertex 2.89 -2.99 0
vertex 3.51 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.51 -2.99 6.66
vertex 2.89 -3.61 6.66
vertex 3.51 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.51 -2.99 6.66
vertex 2.89 -2.99 6.66
vertex 2.89 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.89 4.97 6.66
vertex 2.89 4.97 0
vertex 3.51 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.51 4.97 6.66
vertex 2.89 4.97 6.66
vertex 3.51 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.51 4.97 6.66
vertex 3.51 4.97 0
vertex 3.51 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.51 5.59 6.66
vertex 3.51 4.97 6.66
vertex 3.51 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.51 5.59 6.66
vertex 3.51 5.59 0
vertex 2.89 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.89 5.59 6.66
vertex 3.51 5.59 6.66
vertex 2.89 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.89 5.59 6.66
vertex 2.89 5.59 0
vertex 2.89 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.89 4.97 6.66
vertex 2.89 5.59 6.66
vertex 2.89 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.51 4.97 0
vertex 2.89 4.97 0
vertex 3.51 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.89 4.97 0
vertex 2.89 5.59 0
vertex 3.51 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.51 5.59 6.66
vertex 2.89 4.97 6.66
vertex 3.51 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.51 5.59 6.66
vertex 2.89 5.59 6.66
vertex 2.89 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.29 -3.61 6.66
vertex 9.29 -3.61 0
vertex 9.91 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.91 -3.61 6.66
vertex 9.29 -3.61 6.66
vertex 9.91 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.91 -3.61 6.66
vertex 9.91 -3.61 0
vertex 9.91 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.91 -2.99 6.66
vertex 9.91 -3.61 6.66
vertex 9.91 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.91 -2.99 6.66
vertex 9.91 -2.99 0
vertex 9.29 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.29 -2.99 6.66
vertex 9.91 -2.99 6.66
vertex 9.29 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.29 -2.99 6.66
vertex 9.29 -2.99 0
vertex 9.29 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.29 -3.61 6.66
vertex 9.29 -2.99 6.66
vertex 9.29 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.91 -3.61 0
vertex 9.29 -3.61 0
vertex 9.91 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.29 -3.61 0
vertex 9.29 -2.99 0
vertex 9.91 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.91 -2.99 6.66
vertex 9.29 -3.61 6.66
vertex 9.91 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.91 -2.99 6.66
vertex 9.29 -2.99 6.66
vertex 9.29 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.29 4.97 6.66
vertex 9.29 4.97 0
vertex 9.91 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.91 4.97 6.66
vertex 9.29 4.97 6.66
vertex 9.91 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.91 4.97 6.66
vertex 9.91 4.97 0
vertex 9.91 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.91 5.59 6.66
vertex 9.91 4.97 6.66
vertex 9.91 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.91 5.59 6.66
vertex 9.91 5.59 0
vertex 9.29 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.29 5.59 6.66
vertex 9.91 5.59 6.66
vertex 9.29 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.29 5.59 6.66
vertex 9.29 5.59 0
vertex 9.29 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.29 4.97 6.66
vertex 9.29 5.59 6.66
vertex 9.29 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.91 4.97 0
vertex 9.29 4.97 0
vertex 9.91 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.29 4.97 0
vertex 9.29 5.59 0
vertex 9.91 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.91 5.59 6.66
vertex 9.29 4.97 6.66
vertex 9.91 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.91 5.59 6.66
vertex 9.29 5.59 6.66
vertex 9.29 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15.69 -3.61 6.66
vertex 15.69 -3.61 0
vertex 16.31 -3.61 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 16.31 -3.61 6.66
vertex 15.69 -3.61 6.66
vertex 16.31 -3.61 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.31 -3.61 6.66
vertex 16.31 -3.61 0
vertex 16.31 -2.99 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.31 -2.99 6.66
vertex 16.31 -3.61 6.66
vertex 16.31 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 16.31 -2.99 6.66
vertex 16.31 -2.99 0
vertex 15.69 -2.99 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15.69 -2.99 6.66
vertex 16.31 -2.99 6.66
vertex 15.69 -2.99 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.69 -2.99 6.66
vertex 15.69 -2.99 0
vertex 15.69 -3.61 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.69 -3.61 6.66
vertex 15.69 -2.99 6.66
vertex 15.69 -3.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.31 -3.61 0
vertex 15.69 -3.61 0
vertex 16.31 -2.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.69 -3.61 0
vertex 15.69 -2.99 0
vertex 16.31 -2.99 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.31 -2.99 6.66
vertex 15.69 -3.61 6.66
vertex 16.31 -3.61 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.31 -2.99 6.66
vertex 15.69 -2.99 6.66
vertex 15.69 -3.61 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15.69 4.97 6.66
vertex 15.69 4.97 0
vertex 16.31 4.97 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 16.31 4.97 6.66
vertex 15.69 4.97 6.66
vertex 16.31 4.97 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.31 4.97 6.66
vertex 16.31 4.97 0
vertex 16.31 5.59 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.31 5.59 6.66
vertex 16.31 4.97 6.66
vertex 16.31 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 16.31 5.59 6.66
vertex 16.31 5.59 0
vertex 15.69 5.59 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15.69 5.59 6.66
vertex 16.31 5.59 6.66
vertex 15.69 5.59 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.69 5.59 6.66
vertex 15.69 5.59 0
vertex 15.69 4.97 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.69 4.97 6.66
vertex 15.69 5.59 6.66
vertex 15.69 4.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.31 4.97 0
vertex 15.69 4.97 0
vertex 16.31 5.59 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.69 4.97 0
vertex 15.69 5.59 0
vertex 16.31 5.59 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.31 5.59 6.66
vertex 15.69 4.97 6.66
vertex 16.31 4.97 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.31 5.59 6.66
vertex 15.69 5.59 6.66
vertex 15.69 4.97 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -16.9 -3.68 7.74
vertex -16.9 -3.68 6.66
vertex 16.9 -3.68 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 16.9 -3.68 7.74
vertex -16.9 -3.68 7.74
vertex 16.9 -3.68 6.66
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.9 -3.68 7.74
vertex 16.9 -3.68 6.66
vertex 16.9 -2.92 6.66
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.9 -2.92 7.74
vertex 16.9 -3.68 7.74
vertex 16.9 -2.92 6.66
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 16.9 -2.92 7.74
vertex 16.9 -2.92 6.66
vertex -16.9 -2.92 6.66
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -16.9 -2.92 7.74
vertex 16.9 -2.92 7.74
vertex -16.9 -2.92 6.66
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.9 -2.92 7.74
vertex -16.9 -2.92 6.66
vertex -16.9 -3.68 6.66
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.9 -3.68 7.74
vertex -16.9 -2.92 7.74
vertex -16.9 -3.68 6.66
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.9 -3.68 6.66
vertex -16.9 -3.68 6.66
vertex 16.9 -2.92 6.66
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.9 -3.68 6.66
vertex -16.9 -2.92 6.66
vertex 16.9 -2.92 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.9 -2.92 7.74
vertex -16.9 -3.68 7.74
vertex 16.9 -3.68 7.74
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.9 -2.92 7.74
vertex -16.9 -2.92 7.74
vertex -16.9 -3.68 7.74
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -16.9 4.9 7.74
vertex -16.9 4.9 6.66
vertex 16.9 4.9 6.66
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 16.9 4.9 7.74
vertex -16.9 4.9 7.74
vertex 16.9 4.9 6.66
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.9 4.9 7.74
vertex 16.9 4.9 6.66
vertex 16.9 5.66 6.66
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.9 5.66 7.74
vertex 16.9 4.9 7.74
vertex 16.9 5.66 6.66
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 16.9 5.66 7.74
vertex 16.9 5.66 6.66
vertex -16.9 5.66 6.66
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -16.9 5.66 7.74
vertex 16.9 5.66 7.74
vertex -16.9 5.66 6.66
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.9 5.66 7.74
vertex -16.9 5.66 6.66
vertex -16.9 4.9 6.66
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.9 4.9 7.74
vertex -16.9 5.66 7.74
vertex -16.9 4.9 6.66
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.9 4.9 6.66
vertex -16.9 4.9 6.66
vertex 16.9 5.66 6.66
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.9 4.9 6.66
vertex -16.9 5.66 6.66
vertex 16.9 5.66 6.66
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.9 5.66 7.74
vertex -16.9 4.9 7.74
vertex 16.9 4.9 7.74
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.9 5.66 7.74
vertex -16.9 5.66 7.74
vertex -16.9 4.9 7.74
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -16.22 -8.2 8.6
vertex -16.22 -8.2 7.76
vertex -15.78 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -15.78 -8.2 8.6
vertex -16.22 -8.2 8.6
vertex -15.78 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.78 -8.2 8.6
vertex -15.78 -8.2 7.76
vertex -15.78 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -15.78 8.2 8.6
vertex -15.78 -8.2 8.6
vertex -15.78 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -15.78 8.2 8.6
vertex -15.78 8.2 7.76
vertex -16.22 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -16.22 8.2 8.6
vertex -15.78 8.2 8.6
vertex -16.22 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.22 8.2 8.6
vertex -16.22 8.2 7.76
vertex -16.22 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -16.22 -8.2 8.6
vertex -16.22 8.2 8.6
vertex -16.22 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.78 -8.2 7.76
vertex -16.22 -8.2 7.76
vertex -15.78 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.22 -8.2 7.76
vertex -16.22 8.2 7.76
vertex -15.78 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.78 8.2 8.6
vertex -16.22 -8.2 8.6
vertex -15.78 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.78 8.2 8.6
vertex -16.22 8.2 8.6
vertex -16.22 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -13.02 -8.2 8.6
vertex -13.02 -8.2 7.76
vertex -12.58 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -12.58 -8.2 8.6
vertex -13.02 -8.2 8.6
vertex -12.58 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -12.58 -8.2 8.6
vertex -12.58 -8.2 7.76
vertex -12.58 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -12.58 8.2 8.6
vertex -12.58 -8.2 8.6
vertex -12.58 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -12.58 8.2 8.6
vertex -12.58 8.2 7.76
vertex -13.02 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -13.02 8.2 8.6
vertex -12.58 8.2 8.6
vertex -13.02 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -13.02 8.2 8.6
vertex -13.02 8.2 7.76
vertex -13.02 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -13.02 -8.2 8.6
vertex -13.02 8.2 8.6
vertex -13.02 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.58 -8.2 7.76
vertex -13.02 -8.2 7.76
vertex -12.58 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.02 -8.2 7.76
vertex -13.02 8.2 7.76
vertex -12.58 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12.58 8.2 8.6
vertex -13.02 -8.2 8.6
vertex -12.58 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12.58 8.2 8.6
vertex -13.02 8.2 8.6
vertex -13.02 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.82 -8.2 8.6
vertex -9.82 -8.2 7.76
vertex -9.38 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.38 -8.2 8.6
vertex -9.82 -8.2 8.6
vertex -9.38 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.38 -8.2 8.6
vertex -9.38 -8.2 7.76
vertex -9.38 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -9.38 8.2 8.6
vertex -9.38 -8.2 8.6
vertex -9.38 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.38 8.2 8.6
vertex -9.38 8.2 7.76
vertex -9.82 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.82 8.2 8.6
vertex -9.38 8.2 8.6
vertex -9.82 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.82 8.2 8.6
vertex -9.82 8.2 7.76
vertex -9.82 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -9.82 -8.2 8.6
vertex -9.82 8.2 8.6
vertex -9.82 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.38 -8.2 7.76
vertex -9.82 -8.2 7.76
vertex -9.38 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.82 -8.2 7.76
vertex -9.82 8.2 7.76
vertex -9.38 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.38 8.2 8.6
vertex -9.82 -8.2 8.6
vertex -9.38 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.38 8.2 8.6
vertex -9.82 8.2 8.6
vertex -9.82 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.62 -8.2 8.6
vertex -6.62 -8.2 7.76
vertex -6.18 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.18 -8.2 8.6
vertex -6.62 -8.2 8.6
vertex -6.18 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 -8.2 8.6
vertex -6.18 -8.2 7.76
vertex -6.18 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 8.2 8.6
vertex -6.18 -8.2 8.6
vertex -6.18 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 8.2 8.6
vertex -6.18 8.2 7.76
vertex -6.62 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.62 8.2 8.6
vertex -6.18 8.2 8.6
vertex -6.62 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.62 8.2 8.6
vertex -6.62 8.2 7.76
vertex -6.62 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.62 -8.2 8.6
vertex -6.62 8.2 8.6
vertex -6.62 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -8.2 7.76
vertex -6.62 -8.2 7.76
vertex -6.18 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.62 -8.2 7.76
vertex -6.62 8.2 7.76
vertex -6.18 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.18 8.2 8.6
vertex -6.62 -8.2 8.6
vertex -6.18 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.18 8.2 8.6
vertex -6.62 8.2 8.6
vertex -6.62 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.42 -8.2 8.6
vertex -3.42 -8.2 7.76
vertex -2.98 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.98 -8.2 8.6
vertex -3.42 -8.2 8.6
vertex -2.98 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.98 -8.2 8.6
vertex -2.98 -8.2 7.76
vertex -2.98 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.98 8.2 8.6
vertex -2.98 -8.2 8.6
vertex -2.98 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.98 8.2 8.6
vertex -2.98 8.2 7.76
vertex -3.42 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.42 8.2 8.6
vertex -2.98 8.2 8.6
vertex -3.42 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.42 8.2 8.6
vertex -3.42 8.2 7.76
vertex -3.42 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.42 -8.2 8.6
vertex -3.42 8.2 8.6
vertex -3.42 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.98 -8.2 7.76
vertex -3.42 -8.2 7.76
vertex -2.98 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.42 -8.2 7.76
vertex -3.42 8.2 7.76
vertex -2.98 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.98 8.2 8.6
vertex -3.42 -8.2 8.6
vertex -2.98 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.98 8.2 8.6
vertex -3.42 8.2 8.6
vertex -3.42 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.22 -8.2 8.6
vertex -0.22 -8.2 7.76
vertex 0.22 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.22 -8.2 8.6
vertex -0.22 -8.2 8.6
vertex 0.22 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.22 -8.2 8.6
vertex 0.22 -8.2 7.76
vertex 0.22 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.22 8.2 8.6
vertex 0.22 -8.2 8.6
vertex 0.22 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.22 8.2 8.6
vertex 0.22 8.2 7.76
vertex -0.22 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.22 8.2 8.6
vertex 0.22 8.2 8.6
vertex -0.22 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.22 8.2 8.6
vertex -0.22 8.2 7.76
vertex -0.22 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.22 -8.2 8.6
vertex -0.22 8.2 8.6
vertex -0.22 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.22 -8.2 7.76
vertex -0.22 -8.2 7.76
vertex 0.22 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.22 -8.2 7.76
vertex -0.22 8.2 7.76
vertex 0.22 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.22 8.2 8.6
vertex -0.22 -8.2 8.6
vertex 0.22 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.22 8.2 8.6
vertex -0.22 8.2 8.6
vertex -0.22 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.98 -8.2 8.6
vertex 2.98 -8.2 7.76
vertex 3.42 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -8.2 8.6
vertex 2.98 -8.2 8.6
vertex 3.42 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.42 -8.2 8.6
vertex 3.42 -8.2 7.76
vertex 3.42 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.42 8.2 8.6
vertex 3.42 -8.2 8.6
vertex 3.42 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.42 8.2 8.6
vertex 3.42 8.2 7.76
vertex 2.98 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.98 8.2 8.6
vertex 3.42 8.2 8.6
vertex 2.98 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.98 8.2 8.6
vertex 2.98 8.2 7.76
vertex 2.98 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.98 -8.2 8.6
vertex 2.98 8.2 8.6
vertex 2.98 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -8.2 7.76
vertex 2.98 -8.2 7.76
vertex 3.42 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.98 -8.2 7.76
vertex 2.98 8.2 7.76
vertex 3.42 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 8.2 8.6
vertex 2.98 -8.2 8.6
vertex 3.42 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 8.2 8.6
vertex 2.98 8.2 8.6
vertex 2.98 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.18 -8.2 8.6
vertex 6.18 -8.2 7.76
vertex 6.62 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.62 -8.2 8.6
vertex 6.18 -8.2 8.6
vertex 6.62 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.62 -8.2 8.6
vertex 6.62 -8.2 7.76
vertex 6.62 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.62 8.2 8.6
vertex 6.62 -8.2 8.6
vertex 6.62 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.62 8.2 8.6
vertex 6.62 8.2 7.76
vertex 6.18 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.18 8.2 8.6
vertex 6.62 8.2 8.6
vertex 6.18 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.18 8.2 8.6
vertex 6.18 8.2 7.76
vertex 6.18 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.18 -8.2 8.6
vertex 6.18 8.2 8.6
vertex 6.18 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.62 -8.2 7.76
vertex 6.18 -8.2 7.76
vertex 6.62 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.18 -8.2 7.76
vertex 6.18 8.2 7.76
vertex 6.62 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.62 8.2 8.6
vertex 6.18 -8.2 8.6
vertex 6.62 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.62 8.2 8.6
vertex 6.18 8.2 8.6
vertex 6.18 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.38 -8.2 8.6
vertex 9.38 -8.2 7.76
vertex 9.82 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.82 -8.2 8.6
vertex 9.38 -8.2 8.6
vertex 9.82 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.82 -8.2 8.6
vertex 9.82 -8.2 7.76
vertex 9.82 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9.82 8.2 8.6
vertex 9.82 -8.2 8.6
vertex 9.82 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.82 8.2 8.6
vertex 9.82 8.2 7.76
vertex 9.38 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.38 8.2 8.6
vertex 9.82 8.2 8.6
vertex 9.38 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.38 8.2 8.6
vertex 9.38 8.2 7.76
vertex 9.38 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 9.38 -8.2 8.6
vertex 9.38 8.2 8.6
vertex 9.38 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.82 -8.2 7.76
vertex 9.38 -8.2 7.76
vertex 9.82 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.38 -8.2 7.76
vertex 9.38 8.2 7.76
vertex 9.82 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.82 8.2 8.6
vertex 9.38 -8.2 8.6
vertex 9.82 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.82 8.2 8.6
vertex 9.38 8.2 8.6
vertex 9.38 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 12.58 -8.2 8.6
vertex 12.58 -8.2 7.76
vertex 13.02 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13.02 -8.2 8.6
vertex 12.58 -8.2 8.6
vertex 13.02 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13.02 -8.2 8.6
vertex 13.02 -8.2 7.76
vertex 13.02 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13.02 8.2 8.6
vertex 13.02 -8.2 8.6
vertex 13.02 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 13.02 8.2 8.6
vertex 13.02 8.2 7.76
vertex 12.58 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12.58 8.2 8.6
vertex 13.02 8.2 8.6
vertex 12.58 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.58 8.2 8.6
vertex 12.58 8.2 7.76
vertex 12.58 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.58 -8.2 8.6
vertex 12.58 8.2 8.6
vertex 12.58 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.02 -8.2 7.76
vertex 12.58 -8.2 7.76
vertex 13.02 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.58 -8.2 7.76
vertex 12.58 8.2 7.76
vertex 13.02 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.02 8.2 8.6
vertex 12.58 -8.2 8.6
vertex 13.02 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.02 8.2 8.6
vertex 12.58 8.2 8.6
vertex 12.58 -8.2 8.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15.78 -8.2 8.6
vertex 15.78 -8.2 7.76
vertex 16.22 -8.2 7.76
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 16.22 -8.2 8.6
vertex 15.78 -8.2 8.6
vertex 16.22 -8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.22 -8.2 8.6
vertex 16.22 -8.2 7.76
vertex 16.22 8.2 7.76
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 16.22 8.2 8.6
vertex 16.22 -8.2 8.6
vertex 16.22 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 16.22 8.2 8.6
vertex 16.22 8.2 7.76
vertex 15.78 8.2 7.76
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15.78 8.2 8.6
vertex 16.22 8.2 8.6
vertex 15.78 8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.78 8.2 8.6
vertex 15.78 8.2 7.76
vertex 15.78 -8.2 7.76
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15.78 -8.2 8.6
vertex 15.78 8.2 8.6
vertex 15.78 -8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.22 -8.2 7.76
vertex 15.78 -8.2 7.76
vertex 16.22 8.2 7.76
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.78 -8.2 7.76
vertex 15.78 8.2 7.76
vertex 16.22 8.2 7.76
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.22 8.2 8.6
vertex 15.78 -8.2 8.6
vertex 16.22 -8.2 8.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.22 8.2 8.6
vertex 15.78 8.2 8.6
vertex 15.78 -8.2 8.6
endloop
endfacet
endsolid PrimaryFrame
```

</details>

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
