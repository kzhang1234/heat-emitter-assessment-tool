# EmitterFit — Heat Emitter Assessment Tool (Beta)

**Use the tool:** https://emitterfit.lbl.gov

EmitterFit is a free, browser-based screening tool that checks whether a building's existing hydronic heat emitters can still meet its heating load at lower supply-water temperatures. That is the key question when a conventional boiler is replaced with a condensing boiler or an air-to-water heat pump, both of which work best with cooler water.

## What it does

- Estimates the heat output of existing emitters: **fin-tube baseboard**, **cast-iron baseboard** and **cast-iron radiators**.
- Compares that output with the design heating load you enter, and reports:
  - whether each room or zone meets its load at your chosen supply-water temperature,
  - an **oversizing factor** (emitter output ÷ heating load),
  - the **lowest supply-water temperature** that still meets the load,
  - an indication of **condensing-boiler** and **heat-pump** compatibility.

## Two modes

| | Quick | Detailed |
|---|---|---|
| For | Fast field screening (e.g., contractors) | Design work with more known inputs |
| Structure | By room, by floor, or whole house | Zones and piping circuits |
| Flow | "Below 4 GPM" or "4 GPM or greater" | Exact flow rate per circuit |
| Piping | Emitters treated as fed in parallel | Series loops: water cools from one emitter to the next; live schematic |

## Features

- **Save and load inputs.** Download your inputs as a CSV file, edit it in Excel if you like, and load it back later (CSV or Excel .xlsx).
- **Export report.** Print or save a PDF of the results, labeled with an optional site name.
- Works on desktop and phone. No sign-in, and nothing is sent to a server: all calculations and files stay in your browser.

## How the estimates are made

- **Fin-tube and cast-iron baseboard:** curves fitted to published manufacturer (I=B=R) ratings, with the 15% heating-effect allowance removed and an adjustment for room temperatures above 65°F.
- **Cast-iron radiators:** radiation (EDR) per section from standard sizing tables for column and tube radiators, with output from an established cast-iron radiator curve.
- **Temperature drop:** each emitter's outlet temperature is calculated from its output and the water flow through it.

## Limitations

EmitterFit is an early-screening tool. Results rest on published ratings, fitted curves and simplifying assumptions, and are only as reliable as the inputs. It does not replace a room-by-room heat-loss (Manual J) calculation, professional engineering judgment or on-site verification. See the full disclaimer on the site.

## About this repository

The whole tool is a single self-contained file, `index.html`, served with GitHub Pages at https://emitterfit.lbl.gov. It can also be opened directly in any modern web browser.

Developed at Lawrence Berkeley National Laboratory.
