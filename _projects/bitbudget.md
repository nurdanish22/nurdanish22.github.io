---
layout: page
title: BitBudget
description: A gamified budgeting app where saving builds houses and overspending wrecks them
importance: 2
category: work
---

**Silver Award, Final Year Project** · Built with a project partner · Completed June 2026 · Flutter, Dart, Riverpod, Hive · Pixel art in Aseprite

<div class="row justify-content-sm-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/home-page.png" class="img-fluid rounded z-depth-1" zoomable=true caption="The town screen: today's spending, savings progress and every house at a glance." %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/profile-and-settings-page.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Profile and settings: pixel avatars, display name and currency." %}
  </div>
</div>

## Summary

BitBudget turns budgeting into building. A savings goal becomes a house that rises stage by stage as you deposit money, and a daily spending limit becomes a house that stays clean, gets damaged or ends up wrecked depending on how well you keep to it. It is designed for university students and young adults aged 18 to 30, who often find budgeting apps too focused on numbers to keep using.

I built it with a project partner. He came up with the house-building concept and led the documentation, logic design and testing. I developed the Flutter app, drew all of the pixel art, and contributed to the research and writing.

## The problem

Popular budgeting apps such as Wallet, Spendee and Budge emphasize functionality and offer little to keep users motivated. For young people who are just starting to manage money, that makes the habit hard to sustain.

I surveyed 30 university students and young adults to find out what they needed:

- 24 named lack of motivation as the biggest challenge in managing their money.
- All 30 rated visual progress as motivating (4 or 5 out of 5, an average of 4.53).
- 28 said expense tracking is essential, but 17 admitted they forget to record expenses.
- 25 wanted savings goals, and 24 wanted daily budget limits.
- 16 said existing apps have interfaces that are too complex.

## From survey to design

| What the survey showed | What the app does |
| --- | --- |
| Motivation is the main challenge, and visual progress motivates everyone | Savings goals and spending limits are shown as houses that change with your behaviour |
| People value savings goals | Each goal is a house that goes through five build stages |
| People want daily limits and forget to log expenses | Each expense house has a daily limit and shows its state straight away |
| Existing apps feel complex | Three simple tabs (town, expenses, savings) and a consistent retro pixel style |

## Where the idea came from

BitBudget started as a different game. Inspired by the roguelike card game Balatro, the first version was a poker-style deck builder: the more you saved, the higher your card climbed, from the 10 of spades up to the king, and neglected expenses made your card deteriorate. That pixel look from Balatro stayed to the end.

As an IIUM project, a poker theme wasn't allowed, so my partner proposed building houses instead. It fit the university's values well, and our supervisor liked it:

- Building houses is building your future, your faith and your responsibility.
- Maintaining them is staying consistent with your amanah (trust) over wealth.
- Each finished home stands for your discipline and tawakkul (trust in Allah).

We switched to the house mechanic.

## From wireframes to the final app

In the first semester of the project, we built a high-fidelity prototype in Figma to show the idea and the screen flow. Because it was a mock prototype with no working code, the supervisor allowed AI-generated placeholder art for the houses, on one condition: none of it could reach the final app, and I would draw the real art myself.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/figma-wireframes.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Early Figma wireframes: start screen, savings dashboard, construction progress and an overspending warning. The house art here is AI-generated placeholder art, and none of it is in the final app." %}
  </div>
</div>

## Pixel art, made by hand

For the final app I replaced the placeholders. Every house, wall, window and damage state was drawn from scratch in Aseprite. I started with one small set built from soft wood tones, dark shadows, slate-blue windows and muted red roofs, then expanded to five savings houses and three expense houses, from a thatched hut to an apartment block. Each one has its own materials and its own damaged and wrecked look. Sprites are exported as transparent PNGs so they stay crisp on any phone screen. I used reference images, but I drew every sprite by hand.

I believe AI is best used for utilitarian tasks, not creative ones, so none of the art is generated. AI helped with parts of the Flutter code, but the art was always mine.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/aseprite-workspace.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Drawing a house sprite in Aseprite, with the clean and wrecked versions on the right." %}
  </div>
</div>

## The sprite set

The final set has 34 sprites, plus the first set I started with.

**My first set.** These were my first sprites, drawn in Aseprite before I expanded to more house types.


<div class="row text-center small text-muted">
    <div class="col px-1">Foundation laid</div>
    <div class="col px-1">Just started</div>
    <div class="col px-1">Halfway there</div>
    <div class="col px-1">75% built</div>
    <div class="col px-1">Complete</div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-x-a.png" alt="First savings house, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-x-b.png" alt="First savings house, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-x-c.png" alt="First savings house, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-x-d.png" alt="First savings house, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-x-e.png" alt="First savings house, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row justify-content-center" style="max-width: 60%; margin: 0 auto;">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-x-good.png" alt="First expense house, good" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-x-damaged.png" alt="First expense house, damaged" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-x-wrecked.png" alt="First expense house, wrecked" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>


**Savings houses.** Five houses, each built in five stages as a goal fills up.


<div class="row text-center small text-muted">
    <div class="col px-1">Foundation laid</div>
    <div class="col px-1">Just started</div>
    <div class="col px-1">Halfway there</div>
    <div class="col px-1">75% built</div>
    <div class="col px-1">Complete</div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-1-a.png" alt="Savings house 1, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-1-b.png" alt="Savings house 1, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-1-c.png" alt="Savings house 1, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-1-d.png" alt="Savings house 1, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-1-e.png" alt="Savings house 1, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-2-a.png" alt="Savings house 2, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-2-b.png" alt="Savings house 2, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-2-c.png" alt="Savings house 2, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-2-d.png" alt="Savings house 2, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-2-e.png" alt="Savings house 2, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-3-a.png" alt="Savings house 3, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-3-b.png" alt="Savings house 3, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-3-c.png" alt="Savings house 3, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-3-d.png" alt="Savings house 3, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-3-e.png" alt="Savings house 3, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-4-a.png" alt="Savings house 4, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-4-b.png" alt="Savings house 4, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-4-c.png" alt="Savings house 4, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-4-d.png" alt="Savings house 4, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-4-e.png" alt="Savings house 4, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-5-a.png" alt="Savings house 5, stage A" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-5-b.png" alt="Savings house 5, stage B" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-5-c.png" alt="Savings house 5, stage C" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-5-d.png" alt="Savings house 5, stage D" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/savings-house-5-e.png" alt="Savings house 5, stage E" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>


**Expense houses.** Three houses, each in clean, damaged and wrecked states.


<div class="row text-center small text-muted" style="max-width: 60%; margin: 0 auto;">
    <div class="col px-1">Clean</div>
    <div class="col px-1">Damaged</div>
    <div class="col px-1">Wrecked</div>
</div>

<div class="row justify-content-center" style="max-width: 60%; margin: 0 auto;">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-1-clean.png" alt="Expense house 1, clean" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-1-damaged.png" alt="Expense house 1, damaged" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-1-wrecked.png" alt="Expense house 1, wrecked" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row justify-content-center" style="max-width: 60%; margin: 0 auto;">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-2-clean.png" alt="Expense house 2, clean" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-2-damaged.png" alt="Expense house 2, damaged" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-2-wrecked.png" alt="Expense house 2, wrecked" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

<div class="row justify-content-center" style="max-width: 60%; margin: 0 auto;">
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-3-clean.png" alt="Expense house 3, clean" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-3-damaged.png" alt="Expense house 3, damaged" class="img-fluid" style="image-rendering: pixelated;"></div>
    <div class="col text-center px-1"><img src="/assets/img/bitbudget/sprites/expenses-house-3-wrecked.png" alt="Expense house 3, wrecked" class="img-fluid" style="image-rendering: pixelated;"></div>
</div>

## How the houses respond

**Expenses.** A house reflects how your day is going against its daily limit. Within the limit it stays clean. Up to 1.5 times over, it is damaged, and beyond that it is wrecked. The status tag and the progress bar change colour as well, from green to amber to red, so you get a warning without reading a number. A monthly bar sits below the daily one, so the daily limit never hides the bigger picture.

<div class="row justify-content-sm-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/expense-apartment-clean.png" class="img-fluid rounded z-depth-1" zoomable=true caption="An expense house within its daily limit." %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/expense-apartment-wrecked.png" class="img-fluid rounded z-depth-1" zoomable=true caption="The same expense house, wrecked after spending 1.5x more than the daily limit." %}
  </div>
</div>

**Savings.** A savings goal is built in five stages, at 0, 25, 50, 75 and 100 percent of the target: foundation laid, just started, halfway there, 75% built and complete. At 100 percent the bar turns gold and a goal-achieved message appears. If you entered the wrong target, you can edit the goal instead of deleting and rebuilding the house.

<div class="row justify-content-sm-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/bitbudget/savings-loft-halfway.png" class="img-fluid rounded z-depth-1" zoomable=true caption="A savings goal at 50 percent: halfway there." %}
  </div>
</div>

## Design problems along the way

- **The carousel.** I started with the savings page. Getting the houses to scroll as a carousel, not a plain list, took several attempts. Once it worked, the expenses page reused the same carousel.
- **The neighborhood.** I wanted the town to be a real pixel park where your houses stand and show your progress. Combining pixel art with code made that too hard for the time we had, so I replaced it with a simple town overview list.

## Testing and feedback

In May 2026, three KICT students ran the prototype through a 13-step user acceptance test. Twelve steps passed. One failed: an apartment house type showed the cottage sprite instead. The testers found the app responsive, clean and easy to use, and said that separating goal-setting from expense tracking kept it clear. They suggested options to edit, reschedule or cancel entries and fixes to some house templates. In response I added an edit option for savings goals, editable spending limits and a monthly budget view on the expenses page.

At the final showcase, friends, students, lecturers and examiners tried the app. It was well received, and few teams had combined a game and a system in one mobile app.

## What I would do next

- **Add life to the interface.** Visual feedback is currently static sprite swaps. I would add transitions, animated pixel movement and sound effects for small moments of delight. I think this was the biggest gap.
- **Revisit the neighborhood.** Build the pixel town properly instead of the list.
- **Finish the feedback list.** Editing past transactions, pinning important goals to the top and richer spending summaries are still to do.
- **Go beyond one device.** Data is stored on the phone only, so cloud sync and backup would come next.
