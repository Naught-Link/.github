<div align="center">

<img src="https://raw.githubusercontent.com/Naught-Link/.github/main/profile/assets/naught-monogram.png" width="144" alt="Naught Labs white monogram on charcoal" />

# Naught Labs

**Distributed systems · Computational geometry · Performance engineering**

[![Website](https://img.shields.io/badge/Website-Naught_Labs-111C15?style=flat-square&logoColor=5BFF4A)](https://naughtlabs.space)
[![Founder](https://img.shields.io/badge/Founder-dejaguarkyng-111C15?style=flat-square&logo=github&logoColor=5BFF4A)](https://github.com/dejaguarkyng)

<sub><a href="#01--identity">IDENTITY</a> &nbsp; / &nbsp; <a href="#02--how-naught-works">SYSTEM</a> &nbsp; / &nbsp; <a href="#03--on-the-bench">ON THE BENCH</a></sub>

</div>

---

## 01 / Identity

Can a laptop borrow computing power for **one calculation** without moving the whole application? That’s the question behind Naught. We study the library calls that different programs already share, looking for places where one implementation could shorten the wait in more than one application.

```text
$ lab brief
  unit of work    one calculation, not a desktop session
  baseline        the application's original implementation
  success         the right result, less time for the whole task
```

## 02 / How Naught works

The application stays on your computer. At a supported library call, Naught can choose where the calculation runs. Moving it only makes sense if sending the inputs, doing the work, and returning the result takes less time than doing it locally. For calls Naught doesn’t support, the original library remains the default.

## 03 / On the bench

FreeCAD turns curved parts into triangle meshes. KiCad does the same when exporting a circuit board to STL. Their source code points to the **same Open CASCADE mesher**. That makes them a useful pair for our next experiment: measure how much time each program actually spends meshing before trying to accelerate either one.

[FreeCAD’s mesh call](https://github.com/FreeCAD/FreeCAD/blob/1.0.2/src/Mod/MeshPart/App/Mesher.cpp#L228) · [KiCad’s mesh call](https://github.com/KiCad/kicad-source-mirror/blob/9.0.0/pcbnew/exporters/step/step_pcb_model.cpp#L2947)
