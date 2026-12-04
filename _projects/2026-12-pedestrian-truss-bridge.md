---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 design project. A 12 m pedestrian truss bridge, sized for minimum weight with a factor of safety of 2
technologies:
  - Statics (method of joints)
  - Unit-load method for deflection
  - Excel
featured: true
image: /assets/images/truss/model/model-side.jpg
imagealt: Side view of a 1:20 cardboard model of a Pratt truss bridge
---

## Executive Summary

The goal was to design the two side trusses of a 12 m pedestrian bridge that carries 30 kN, with a factor of safety of at least 2, deflection under 25 mm, and as little weight as possible. I compared Pratt, Howe and Warren trusses in steel and aluminum, at heights from 2.0 to 3.0 m. The lightest design that passes every check is a **Pratt truss, 2.0 m tall, made of aluminum 6061-T6 square tubes**. Both trusses together weigh **59 kg**, the minimum factor of safety is **2.16** and the midspan deflection is **14.8 mm**.

---

## 1. Idea Sketches

I looked at three common bridge trusses (Pratt, Howe and Warren) and sketched each one before picking a design.

![Hand sketches of truss ideas]({{ '/assets/images/truss/hand/hand-ideas.jpg' | relative_url }})

---

## 2. Given, Find, Plan and Free-Body Diagrams

My full hand-written method, page by page. I wrote every step in symbols, then put the numbers into Excel.

<div style="display:flex; gap:12px; overflow-x:auto; scroll-snap-type:x mandatory; padding-bottom:8px;">
  <img src="{{ '/assets/images/truss/hand/method-01.jpg' | relative_url }}" alt="Method page 1 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-02.jpg' | relative_url }}" alt="Method page 2 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-03.jpg' | relative_url }}" alt="Method page 3 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-04.jpg' | relative_url }}" alt="Method page 4 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-05.jpg' | relative_url }}" alt="Method page 5 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-06.jpg' | relative_url }}" alt="Method page 6 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-07.jpg' | relative_url }}" alt="Method page 7 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-08.jpg' | relative_url }}" alt="Method page 8 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-09.jpg' | relative_url }}" alt="Method page 9 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
  <img src="{{ '/assets/images/truss/hand/method-10.jpg' | relative_url }}" alt="Method page 10 of 10" style="flex:0 0 60%; max-width:60%; scroll-snap-align:center; border:1px solid #ccc;">
</div>

*Pages 1–10: scroll or swipe sideways →*

---

## 3. Excel Calculations

All of the calculations are in one Excel workbook that only uses formulas, so changing an input (height, material, tube size) updates every result: [**Download the design workbook (.xlsx)**]({{ '/assets/files/Truss_Bridge_Design.xlsx' | relative_url }})

You can also look through the workbook right here (use the sheet tabs at the bottom):

<iframe src="https://view.officeapps.live.com/op/embed.aspx?src=https%3A%2F%2Fet458.github.io%2Fportfolio%2Fassets%2Ffiles%2FTruss_Bridge_Design.xlsx" width="100%" height="600" frameborder="0"></iframe>

---

## 4. Final Design

I went with a **Pratt truss**: 12 m long, **2.0 m tall** and 2.0 m wide, split into 6 panels of 2 m. Each of the two side trusses carries half of the 30 kN load (15 kN). In a Pratt truss the long diagonals are in tension, so they can be thin, and only the top chord, end posts and verticals have to resist buckling. The members are **aluminum 6061-T6 square tubes**, all 2 mm thick:

| Member | Tube size |
|---|---|
| Top chord | 50 × 50 mm |
| End posts | 60 × 60 mm |
| Bottom chord | 20 × 20 mm |
| Diagonals | 20 × 20 mm |
| Verticals | 25 × 25 mm |

| Result | Requirement | My design |
|---|---|---|
| Minimum factor of safety | ≥ 2.0 | **2.16** ✅ |
| Midspan deflection | ≤ 25 mm | **14.8 mm** ✅ |
| Total mass (both trusses) | as low as possible | **59 kg** |

### Member forces

Found with the method of joints, including self-weight. Only the left half is listed, because the right half is the same by symmetry. Positive is tension (T), negative is compression (C).

| Member | Force (kN) | T / C | Factor of safety |
|---|---|---|---|
| L0L1, L1L2 (bottom chord) | +6.37 | T | 6.21 |
| L2L3 (bottom chord) | +10.20 | T | 3.88 |
| U1U2 (top chord) | −10.20 | C | 2.50 |
| U2U3 (top chord) | −11.47 | C | 2.22 |
| L0U1 (end post) | −9.01 | C | 2.50 |
| L1U1 (vertical) | +2.51 | T | 20.1 |
| L2U2 (vertical) | −1.31 | C | **2.16** (lowest) |
| L3U3 (vertical) | −0.03 | C | 112 |
| U1L2 (diagonal) | +5.41 | T | 7.32 |
| U2L3 (diagonal) | +1.80 | T | 22.0 |

For compression members the factor of safety is the lower of yield and Euler buckling. Buckling controlled every time.

### Comparing my iterations

Each design below is 2.0 m tall, with every member group sized to the smallest tube that still gives FOS ≥ 2.

| Truss | Material | Mass (kg) | Deflection (mm) | Min FOS |
|---|---|---|---|---|
| **Pratt** | **Aluminum** | **59.0** | **14.8** | **2.16** |
| Howe | Aluminum | 71.6 | 18.9 | 2.34 |
| Warren | Aluminum | 80.2 | 14.2 | 2.04 |
| Pratt | Steel | 139.2 | 6.2 | 2.02 |
| Howe | Steel | 160.5 | 7.5 | 2.12 |
| Warren | Steel | 186.3 | 5.8 | 2.54 |

Pratt wins because its long diagonals are in tension, so they can be thin and never buckle. Aluminum is about a third the density of steel, so it is much lighter, and it still stays under the 25 mm limit. Making the Pratt truss taller made it heavier (aluminum: 59.0 kg at 2.0 m, 67.3 kg at 2.5 m, 79.5 kg at 3.0 m), because the longer compression members need bigger tubes to avoid buckling. My first guess was a steel Pratt truss with every member the same 50 × 3 mm tube, at 458 kg, so sizing each member group separately made the biggest difference.

### Recommendations

- **Uneven crowds:** I designed for the full uniform load. With people on only half the bridge, diagonal U2L3 goes into compression and its 20 mm tube could buckle. Using 30 × 30 × 2 mm diagonals fixes this for about 5 kg more.
- **Connections:** real joints are bolted or welded plates, not perfect pins, and 20 mm tubes are hard to connect. Slightly bigger tubes would make it easier to build.
- **Bracing:** the top chord needs sideways bracing at every top joint for my buckling lengths to be valid.
- **Vibration and fatigue:** a light aluminum bridge can bounce under footsteps, and aluminum welds are sensitive to fatigue, so both should be checked in a real design.

![Hand drawing of the final truss]({{ '/assets/images/truss/hand/hand-final-truss.jpg' | relative_url }})

---

## 5. Cardboard Model

I built a 1:20 scale cardboard model of the final truss. At that scale the 12 m span is 60 cm and the 2 m height is 10 cm. It shows the shape and member layout and was not load tested.

<video controls muted playsinline width="360" src="{{ '/assets/videos/model-walkaround.mp4' | relative_url }}"></video>

![Model side view]({{ '/assets/images/truss/model/model-side.jpg' | relative_url }})

![Model front view]({{ '/assets/images/truss/model/model-front.jpg' | relative_url }})

![Model top view]({{ '/assets/images/truss/model/model-top.jpg' | relative_url }})

---

## 6. Reflection

This project was hard to get started on, but once I got going and made a few mistakes, it started to click. I began by looking up truss designs online and picking three familiar ones (Pratt, Howe and Warren), then chose two main materials, steel and aluminum, to compare. Using Excel the way we learned in class made the rest much simpler. I could set up every equation with formulas and let the spreadsheet do the math, which made it easy to test different heights, materials and tube sizes. The trickiest part was the drawings and making sure my trusses were correct, especially getting every FBD and force direction right before trusting the numbers.

I really enjoyed building the cardboard model. It's precisely to scale (1:20), and it helped me visualise what was happening in the structure: which members are squeezed and which are pulled. The hardest part of the build was keeping everything perfectly aligned. If I did this again, I would load-test the model to compare it with my calculations.

---

## AI Usage Statement

I had never used GitHub before, so I used Claude AI to help me set up this portfolio.

I used it for formatting: it wrote the project page file format, so it basically helped create the text layout, headings, and tables, which I didn't know how to do on github.

I used it to upload my photos, resize videos, and convert the video to a format browsers can play. It also made the sideways gallery for my method pages.

Also in general, when the site failed to build, I pasted the error message to it. It found the problem (for example: a missing space after a colon in my _config.yml file), and I fixed it myself. It also explained what was wrong every time.

Finally, I also used it to help me recreate a similar Excel file from the in-class activity, but one that would execute the bridge calculations, so just help with Excel formatting and equations.
