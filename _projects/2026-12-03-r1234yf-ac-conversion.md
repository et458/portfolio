---
layout: project
title: Converting a Car A/C System from R-134a to R-1234yf
description: Thermodynamic analysis of what has to change when a car air-conditioning system switches to a low-GWP refrigerant.
technologies: [Thermodynamics, Vapor-compression cycle, Refrigerant property tables]
image: /assets/images/r1234yf-notes-04.jpg
imagealt: T-s diagram of an R-1234yf refrigeration cycle showing the saturation dome, compression, condensation, throttling and evaporation.
---

## The problem

Car manufacturers are moving from R-134a to R-1234yf because R-1234yf has a much lower global warming potential. The question in this MAE 2210 project was simple to state: if a car's A/C has to keep giving the same 6.5 kW of cooling, at the same 5°C evaporator and 50°C condenser temperatures, what actually changes when you swap the refrigerant?

I was given a full R-134a baseline and had to redo the whole cycle for R-1234yf using its property tables.

![Schematic of the R-1234yf vapor-compression cycle with compressor, condenser, expansion valve and evaporator]({{ '/assets/images/r1234yf-notes-03.jpg' | relative_url }})

## How I solved it

I modeled the system as an ideal vapor-compression cycle with a 75% efficient compressor, saturated vapor entering the compressor and saturated liquid leaving the condenser.

1. Read the evaporator and condenser pressures from the saturation table (3.73 bar and 13.02 bar).
2. Fixed each state. State 1 and 3 come straight from the saturation table, and the expansion valve keeps enthalpy constant, so h₄ = h₃.
3. For the compressor, I carried entropy across (s₂s = s₁) to find the ideal exit state, then used the 75% efficiency to get the real one.
4. Used the 6.5 kW load to get the mass flow, then the compressor power, COP, condenser load and compressor volume flow.

The part that surprised me was step 3. For R-134a the ideal compressor exit is superheated, but for R-1234yf it lands just inside the saturation dome (quality 0.972). The superheated table didn't even go low enough in entropy, so I had to recognize that and use the saturation data instead. The real compressor's losses push the exit back out to superheated vapor at about 53°C.

![T-s diagram showing the ideal compressor exit 2s inside the dome and the actual exit 2 just outside it]({{ '/assets/images/r1234yf-notes-04.jpg' | relative_url }})

## R-1234yf State Table

All values come from the R-1234yf property tables, at 5°C in the evaporator and 50°C in the condenser.

| State | Where in the cycle | Phase | T (°C) | P (bar) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|---|
| 1 | Compressor inlet | Saturated vapor | 5 | 3.731 | 366.52 | 1.5987 | 0.048235 |
| 2s | Ideal compressor exit | Wet mixture, x = 0.972 | 50 | 13.023 | 388.59 | 1.5987 (= s₁) | |
| 2 | Actual compressor exit | Superheated vapor | ≈ 53.1 | 13.023 | 395.94 | | |
| 3 | Condenser exit | Saturated liquid | 50 | 13.023 | 269.85 | | |
| 4 | Evaporator inlet | Wet mixture, x = 0.396 | 5 | 3.731 | 269.85 (= h₃) | | |

Saturation values used: at 5°C, h<sub>f</sub> = 206.51 and h<sub>g</sub> = 366.52 kJ/kg. At 50°C, h<sub>g</sub> = 391.98 kJ/kg, s<sub>f</sub> = 1.2312 and s<sub>g</sub> = 1.6092 kJ/kg·K. Since s₁ = 1.5987 is less than s<sub>g</sub> at 50°C, the ideal exit 2s lands inside the dome. Only v₁ is needed, for the compressor inlet volume flow.

## Results

| Quantity | R-134a | R-1234yf | Change |
| --- | --- | --- | --- |
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | -1.3% |
| Pressure ratio | 3.64 | 3.49 | -4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.2% |
| Mass flow (kg/s) | 0.0503 | 0.0672 | +33.6% |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| COP | 3.63 | 3.29 | -9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet flow (m³/h) | 10.19 | 11.68 | +14.6% |

## What I took away

Each kilogram of R-1234yf only absorbs about 75% of the heat R-134a does, so the system has to pump about a third more refrigerant to deliver the same cooling. Because R-1234yf vapor is denser, the volume flow only goes up about 15%, but that still means a compressor with roughly 15% more displacement and an expansion valve sized for the higher flow. The swap also costs about 10% in efficiency.

The bigger lesson for me was that "drop-in replacement" is misleading. Even with identical temperatures and cooling load, the hardware has to change, and the fact that ideal compression ends inside the dome shows why real systems keep some suction superheat to protect the compressor from liquid.

## My hand calculations

My full worked solution, from assumptions through the comparison. Use the arrows or swipe to flip through the pages.

<div class="nc">
  <button class="nc-btn nc-prev" aria-label="Previous page">&#8249;</button>
  <div class="nc-track">
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-01.jpg' | relative_url }}" alt="Handwritten calculations, page 1 of 10" loading="lazy"><figcaption>Page 1 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-02.jpg' | relative_url }}" alt="Handwritten calculations, page 2 of 10" loading="lazy"><figcaption>Page 2 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-03.jpg' | relative_url }}" alt="Handwritten calculations, page 3 of 10" loading="lazy"><figcaption>Page 3 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-04.jpg' | relative_url }}" alt="Handwritten calculations, page 4 of 10" loading="lazy"><figcaption>Page 4 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-05.jpg' | relative_url }}" alt="Handwritten calculations, page 5 of 10" loading="lazy"><figcaption>Page 5 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-06.jpg' | relative_url }}" alt="Handwritten calculations, page 6 of 10" loading="lazy"><figcaption>Page 6 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-07.jpg' | relative_url }}" alt="Handwritten calculations, page 7 of 10" loading="lazy"><figcaption>Page 7 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-08.jpg' | relative_url }}" alt="Handwritten calculations, page 8 of 10" loading="lazy"><figcaption>Page 8 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-09.jpg' | relative_url }}" alt="Handwritten calculations, page 9 of 10" loading="lazy"><figcaption>Page 9 of 10</figcaption></figure>
    <figure class="nc-slide"><img src="{{ '/assets/images/r1234yf-notes-10.jpg' | relative_url }}" alt="Handwritten calculations, page 10 of 10" loading="lazy"><figcaption>Page 10 of 10</figcaption></figure>
  </div>
  <button class="nc-btn nc-next" aria-label="Next page">&#8250;</button>
</div>

<style>
.nc{position:relative;margin:1.5rem 0}
.nc-track{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scroll-behavior:smooth;-webkit-overflow-scrolling:touch}
.nc-slide{flex:0 0 100%;scroll-snap-align:center;margin:0;text-align:center}
.nc-slide img{width:100%;max-height:80vh;object-fit:contain;border:1px solid #ddd;border-radius:6px;background:#fff}
.nc-slide figcaption{font-size:.9rem;color:#666;margin-top:.4rem}
.nc-btn{position:absolute;top:45%;transform:translateY(-50%);z-index:2;width:2.4rem;height:2.4rem;border-radius:50%;border:none;background:rgba(0,0,0,.55);color:#fff;font-size:1.6rem;line-height:1;cursor:pointer}
.nc-prev{left:.4rem} .nc-next{right:.4rem}
</style>

<script>
document.querySelectorAll('.nc').forEach(function(c){
  var t=c.querySelector('.nc-track');
  c.querySelector('.nc-prev').onclick=function(){t.scrollBy({left:-t.clientWidth,behavior:'smooth'});};
  c.querySelector('.nc-next').onclick=function(){t.scrollBy({left:t.clientWidth,behavior:'smooth'});};
});
</script>
