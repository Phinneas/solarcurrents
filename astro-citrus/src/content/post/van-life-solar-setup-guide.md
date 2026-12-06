---
title: "Van Life Solar Setup Guide: Sizing by Season, Not by Summer"
description: "A typical van uses about 820Wh a day. That takes about 200W of solar in summer and about 440W in winter. How to size panels, battery and alternator charging."
faqs:
  - question: "How much solar does a van need?"
    answer: "For a typical build with a compressor fridge, fan, lights, devices and a water pump, about 820Wh a day. That takes roughly 200W of solar in summer and about 440W in December at mid-US latitudes. Most vans fill the winter gap with alternator charging instead of more roof."
  - question: "Is 200W of solar enough for van life?"
    answer: "In summer, for a modest build, yes. 200W delivers about 825Wh on a clear summer day after losses, which covers a fridge, fan and devices. In winter the same panel delivers well under half of that, so you need alternator charging, shore power or a lighter load."
  - question: "Can you run van life on solar alone?"
    answer: "In sunny months, many builds can. Year-round, usually not. Winter sun hours drop to about 2.5 at mid-US latitudes, which cuts output by more than half. A DC-DC charger that adds 367 to 612Wh per hour of driving is the cheapest way to close that gap."
  - question: "Can I run air conditioning on van solar?"
    answer: "Not for long on a typical van roof. A small rooftop AC draws several hundred to over 1,000 watts while it runs. A full roof of panels, usually 400 to 600W, can't keep up through a hot afternoon. Vans that run AC rely on large lithium banks and alternator or shore charging."
publishDate: "17 November 2025"
updatedDate: "5 December 2026"
tags: ["van life", "rv solar", "solar panels", "lifepo4", "sizing"]
coverImage:
  src: "https://images.unsplash.com/photo-1652252421025-0392a97129a3?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMTc3M3wwfDF8c2VhcmNofDl8fGNhciUyMHNvbGFyfGVufDB8fHx8MTc2MzQ0NzI5MXww&ixlib=rb-4.1.0&q=80&w=2000"
  width: 2000
  height: 3000
  alt: "Camper van with solar panels on the roof"
---

A typical van uses about **820 watt-hours a day**. In summer that takes about **200W** of solar. In December, the same van needs about **440W**, because winter sun is less than half as strong. Most van solar guides size for summer. Then winter shows up and the battery is dead by Tuesday.

I size every van system for the worst month you actually live in it. Then I let the alternator do what the roof can't. This guide walks through that, start to finish.

## Quick answer: summer vs. winter sizing

| Season and place | Peak sun hours | Solar needed for 820Wh a day |
|---|---|---|
| Desert Southwest, summer | 6.5 | 168W |
| Much of the US, summer | 5.5 | 199W |
| Spring and fall | 4 | 273W |
| Mid-US latitudes, December | 2.5 | 437W |

> **How I got these numbers:** Solar needed = daily watt-hours ÷ (peak sun hours × 0.75). The 0.75 covers heat, flat roof mounting, wiring and charging losses. A peak sun hour is one hour of full-strength sunlight. NREL publishes averages by location and month in its [solar resource maps](https://nrel.gov/gis/solar-resource-maps). The 820Wh load is my estimate for a common build, broken down below.

The jump from 199W to 437W is the whole story. Same van, same fridge, same habits. The sun changed.

## Build your daily load

Your load is the starting point, not your roof. Here's the build behind my 820Wh:

| Load | How I estimated it | Daily use |
|---|---|---|
| 12V compressor fridge | Warm weather, opened a normal amount | 400Wh |
| Roof fan | About 24W for 8 hours | 190Wh |
| Phones and laptop | Daily charges | 150Wh |
| LED lights | Evenings | 60Wh |
| Water pump | Short bursts | 20Wh |
| **Total** | | **820Wh** |

In winter the mix shifts but the total barely moves. The fan goes off. The fridge works less in a cold van. But lights run longer, and a diesel heater's fan and glow plug add roughly 200 to 300Wh a night. Plan on about the same 820Wh year-round. What changes is the sun.

To build your own, list each device, its watts and its hours per day. Multiply and add. If a label lists amps, multiply by 12 to get watts. If you add Starlink, a CPAP or an induction cooktop, redo the math. Each one can add hundreds of watt-hours.

## Three charging sources, not one

Solar gets the attention. But most full-time vans charge three ways:

1. **Solar.** Free and silent. Strong in summer, weak in winter, useless under trees.
2. **Alternator, through a DC-DC charger.** A 30A charger adds about **367Wh per hour of driving** (30A × 13.6V × 90%). A 50A charger adds about **612Wh**. One hour of driving with a 30A charger covers almost half a day's use.
3. **Shore power.** A campground hookup or a friend's outlet. Fills the battery overnight.

This is why a 200W roof can work in winter. The roof makes about 375Wh on a December day. A 30A DC-DC charger covers the rest in about an hour of driving. Adding a DC-DC charger is often cheaper than adding roof space you don't have.

## Sizing for your season and region

Pick the worst month you plan to be in the van and look up its sun hours on [NREL's maps](https://nrel.gov/gis/solar-resource-maps). Then:

- **Solar watts** = daily Wh ÷ (sun hours × 0.75)
- **Alternator gap** = daily Wh − (solar watts × sun hours × 0.75)
- **Hours of driving to close the gap** = alternator gap ÷ your DC-DC charger's Wh per hour

Example: 400W of solar in December at 2.5 sun hours makes 750Wh. The gap is 70Wh. With a 30A charger, that's about 12 minutes of driving. With 200W of solar, the gap is 445Wh, about 75 minutes of driving. Both work. One needs more roof, the other needs more road.

## The fridge reality check

The fridge is the load that breaks most van systems. It runs all day, every day, and uses more in heat. The common advice that 300 to 400W of solar is enough for a fridge is an average, not a rule. I dig into where it fails in [why 400W isn't enough if you're running a compressor fridge](/posts/van-life-solar-sizing-400w-compressor-fridge/). Read that before you settle on a panel count.

## How much roof you have

Roof space caps your solar. Today's rigid panels produce about **18 to 20 watts per square foot**. A 100W panel takes up about 5 to 6 square feet.

Measure the flat, unshaded roof after you place the fan, vent and any roof rack. Then:

- **Watts that fit** = usable square feet × 18
- If that's less than your winter number, plan on alternator charging for the difference

Flat-mounted panels also lose output compared to tilted ones, especially in winter when the sun sits low. That's part of the 0.75 factor. If you park for weeks at a time, a tilting mount or a portable panel you can aim is worth considering. See the [RV solar panel sizing guide](/posts/rv-solar-panel-sizing-guide/) for roof layout ideas.

## Battery choice and placement

Most vans now use LiFePO4 (lithium iron phosphate) batteries. They give you about 90% of their capacity, weigh far less than lead-acid and last thousands of cycles. My [LiFePO4 solar battery guide](/posts/lifepo4-solar-battery/) covers cost and buying.

**Size:** For 820Wh a day and two days without sun, you need about 1,820Wh usable. That's about 140Ah at 12.8V. I'd round up to **200Ah**. More on bank sizing in [RV solar battery bank](/posts/rv-solar-battery-bank/).

**Placement matters more than most people think.** Heat is the biggest driver of LiFePO4 aging. Sandia National Laboratories measured about 8% capacity loss over three years for LiFePO4 cells stored at 35°C (95°F), versus about 1% at 15°C (59°F) ([Sandia](https://www.osti.gov/servlets/purl/2003268)). A battery under a sunny back seat or near the heater ages faster. Mount it low, inside the insulated cabin and away from the heater outlet.

**Cold is the other limit.** Most LiFePO4 batteries can't safely charge below freezing. For winter vans, buy one with a built-in heater or a low-temperature charge cutoff. Keep it inside the heated space.

**Don't park it at 100%.** Sandia's testing also found that cycling across a wider charge range, 0 to 100% instead of 20 to 80%, sped up fade ([Sandia](https://www.osti.gov/servlets/purl/2003268)). If the van sits for weeks, leave the battery around half full.

## Wiring the system

The basic chain runs like this:

1. **Panels** on the roof, wired in series or parallel
2. **Solar charge controller** (MPPT) that steps panel voltage down to battery voltage
3. **Battery bank**, with a fuse or breaker close to the positive terminal
4. **DC-DC charger** from the starter battery to the house battery
5. **Inverter** for anything that needs a wall plug, sized to your largest AC load
6. **Battery monitor** so you know what's left

Two decisions trip people up. Series or parallel depends on shade and controller voltage, covered in [RV solar panel wiring](/posts/rv-solar-panel-wiring-series-parallel/). Controller size depends on array watts and battery voltage, covered in [MPPT charge controller sizing](/posts/mppt-charge-controller-sizing/).

## Three sample builds

These are starting points, sized with the math above.

| Build | Daily use | Solar | Battery | Alternator | Works for |
|---|---|---|---|---|---|
| Weekender | 520Wh (fridge, fan, phones, lights) | 200W | 100Ah | Optional | Summer trips of 2 to 4 days |
| Full-timer | 820Wh | 300 to 400W | 200Ah | 30A DC-DC | Three seasons, moving every few days |
| Winter full-timer | 820Wh plus a heater's draw | 400W | 300Ah with low-temp protection | 50A DC-DC | Year-round, including northern winters |

The weekender needs about 126W in summer, so 200W gives margin for clouds. The winter build leans on the 50A charger. It adds about 612Wh per hour of driving, enough to make up a gray day in roughly an hour and a half.

## FAQ

### Is 200W enough for van life?

In summer, for a light build, yes. 200W makes about 825Wh on a clear summer day after losses. In winter it makes about 375Wh, less than half of what a typical van uses. Pair it with a DC-DC charger and it can still work year-round.

### Can I run AC on solar?

Not for long. A small rooftop AC can draw several hundred to over 1,000 watts. A full van roof of 400 to 600W can't keep up on a hot afternoon. Vans that run AC lean on large lithium banks, big alternator chargers or shore power.

### Should I add more panels or a DC-DC charger?

If you drive most days, the DC-DC charger. It's cheaper and doesn't need roof space. If you park for a week at a time, more panels, or a portable panel you can move into the sun.

### What about off-grid RVs?

The math is the same, just bigger. See [off-grid RV solar](/posts/off-grid-rv-solar/) for trailer and motorhome builds.
