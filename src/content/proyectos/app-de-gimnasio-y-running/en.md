---
fig: 2
title: "Gym and running app"
summary: "iPhone web app that logs gym and running, suggests the next load and builds the weekly plan with Claude, citing its sources."
date: 2026-10-29
categories:
  - vibe-code
cover: ./portada.jpg
coverAlt: "Three app screens: the weekly plan with a race countdown, a workout with the suggested load, and an exercise card with its muscle map."
repo: "https://github.com/BrunoFrankenstein/gym"
tags:
  - JavaScript
  - PWA
  - Claude Code
  - Strava
  - Apple Watch
  - RepDB
---

This is an iPhone web app that logs gym and running, suggests the load for the next set and builds the weekly plan with Claude, which backs every change with a source. It has no server and no accounts: just HTML and JavaScript files published on GitHub Pages. The first version dates from 25 October 2026; by the 29th there had been eleven. You can [try it on your phone](https://brunofrankenstein.github.io/gym/).

> The screenshots show the real app, in Spanish, with sample data. The loads and runs are not mine, and I do not present training results here.

## Motivation

I wanted strength and running in one place, because they affect each other: a heavy leg session compromises the next day's intervals. And I wanted the plan to come from my data, not from a generic routine.

- **With what is available.** The plan only uses the gym's machines, the days I have and the races I entered.
- **With the reasons.** If the plan raises a load or adds kilometres, it has to say why and which study supports it.
- **No Mac, no App Store.** A PWA installs from Safari and opens full screen.
- **No API bill.** The exchange with Claude is copy and paste, so the subscription is enough.
- **With the data on the phone.** The backup is a file exported by hand.

## How it works

![Diagram of the loop: the app gathers profile, machines, races and log; the request is copied to Claude, which returns the plan as JSON; the plan is trained and the sets go back to the app. Strava and RepDB feed the app, and the plan reaches the Apple Watch.](./01-circuito.jpg)
*One week's loop. Each pass gives Claude more history to adjust the next one.*

There are two levels of help. At the gym, a local rule suggests the load instantly and offline. Once a week, Claude looks at the whole context and builds the full plan.

## The workout screen

![Workout screen with four numbered points: the last time the exercise was done, the app's suggestion, a completed set and Claude's advice.](./02-entrenar.jpg)
*Loads in grey or already filled in are the suggestion; tapping ✓ accepts it.*

1. **Last time:** load × reps, with the RIR after the at sign.
2. **The app's suggestion,** with its reason.
3. **The set:** load, reps and RIR. With empty fields, ✓ fills in the suggestion.
4. **Claude's advice** for that exercise, if the plan includes it.

## When to add weight

The rule is double progression: first add reps at the same load and, once every set reaches the top of the range without going to failure (the point where one more rep is not possible), move up one weight step and return to the bottom.

![Two charts over 14 simulated sessions: reps climb from 8 to 12 and drop back to 8; at that point the load goes from 100 to 105 kg and later to 110 kg.](./03-doble-progresion.jpg)
*Simulated example using the app's real function: 8 to 12 range, 5 kg step and every set at RIR 2. In practice it is never this smooth.*

If the top is reached but too close to failure, the load is repeated. If the bottom is missed even when going to failure, the load drops. The step is each machine's own: suggesting 2.5 kg more is useless if the weight stack jumps in fives.

## Back and forth with Claude

![Three screens: building the request with three modes, the full request text, and the preview of the plan Claude returned, with the Apply button.](./04-pedido-y-plan.jpg)
*Build, paste and review. Nothing is applied without going through the preview.*

The app writes the request with the profile, the machines, the races, the current plan and the last four weeks. There are three modes: new plan, reorganise the week if I skipped sessions, and review progress. Claude explains its logic and ends with a JSON block the app can read:

```json
{
  "nombre": "Dumbbell Bench Press",
  "equipo": "Dumbbells",
  "series": 3,
  "repsMin": 8,
  "repsMax": 12,
  "rir": 2,
  "pesoKg": 20
}
```

The keys are always in Spanish: `nombre` is the exercise and `equipo` is what it is done with, which tells the app how much the load can go up by. If the block is malformed, the app does not apply it and says what to ask Claude to fix it.

## Strava: runs arrive on their own

![Log with a run tagged as Strava and its detail: 5 km in 32:55, heart rate and pace for each kilometre.](./05-strava.jpg)
*An imported run, with pace and heart rate per kilometre.*

![Five-step diagram: authorise, exchange the code for a 6-hour token, fetch the new runs, fill in type, heart rate and pace, and tick the planned session. Steps 3 to 5 repeat every time the app opens.](./06-strava-paso-a-paso.jpg)
*The first two steps happen once; the other three repeat on their own.*

I run with the watch, which already uploads every run to Strava. Typing the same numbers into another app made no sense. The integration talks to Strava straight from the phone, with no server of mine in between.

1. **Authorise.** Strava asks which permission to give the app and returns a single-use code.
2. **Exchange.** That code is swapped for a token that lasts 6 hours and another one used to renew it. The app renews it without asking again.
3. **Fetch what is new.** On opening, and at most every 30 minutes, it looks for runs since the last time minus one day, in case the watch synced late. The first time it brings the last 60 days. Duplicates are discarded by their activity number.
4. **Fill in.** For each run it requests the detail: distance, moving time, elevation gain, average and maximum heart rate, and the splits per kilometre. If the type is missing, it infers it from the name.
5. **Tick the plan.** If a run was planned for that day, it is marked as done.

The splits show how the run really went: if heart rate climbs kilometre after kilometre at the same pace, there is fatigue or a start that was too fast. In the screenshot it goes from 142 to 155 beats at almost the same pace.

The credentials stay on the phone. When exporting a backup you can choose to include those of the Strava app, so they need not be entered again on another phone. The permission to read the account is never saved: after importing, it has to be authorised again. The cost of having no server is that each person has to create their own Strava connection, and Strava [requires a subscription](https://developers.strava.com/docs/getting-started/) for that. Without Strava, runs are entered by hand and everything else works the same.

### What reaches Claude, and what Strava says

When I request a plan, only the numbers of each imported run are included: date, type, distance, time, pace, heart rate, effort and splits. The title, description, map, location and account identifier are left out. Nothing is sent automatically either: each person copies their own data and pastes it into their own Claude account. I receive nothing.

The aim was personal use with the minimum needed. That is a privacy argument, not a permission. The [API policy](https://www.strava.com/legal/api_policy), in force since June 2026, restricts using its data with AI even when it is your own or anonymised, and its only exception is [Strava's official connector](https://support.strava.com/en-us/articles/15401531-how-do-i-connect-strava-to-an-ai-assistant), which works with Claude. This is my reading of the rules: Strava has not reviewed or approved this app.

## From the plan to the Apple Watch

![Numbered recipe for loading a workout of six 800-metre repeats on the Apple Watch, with warm-up, block, recovery and cool-down.](./07-watch.jpg)
*The recipe for loading intervals on the watch.*

There is no way back: a web page cannot write to the watch. Instead, the app says what to tap, step by step and in the order the Apple Watch asks for it.

## The sources

**The exercises** (drawings, muscles and steps) come from RepDB: [Exercise data by RepDB (repdb.co)](https://repdb.co). The body silhouettes come from [react-native-body-highlighter](https://github.com/HichamELBSI/react-native-body-highlighter), under the MIT licence.

**The method** rests on 27 papers and three books. These are the rules that weigh the most:

| Rule in the app | Source |
|---|---|
| More weekly sets, more muscle mass | [Schoenfeld 2017](https://doi.org/10.1080/02640414.2016.1210197) |
| Close to failure, with no need to reach it | [Refalo 2023](https://doi.org/10.1007/s40279-022-01784-y) |
| Adding reps or load: both work | [Plotkin 2022](https://doi.org/10.7717/peerj.14142) |
| Most of the running at an easy pace | [Seiler 2010](https://doi.org/10.1123/ijspp.5.3.276) |
| No run more than 10% longer than the longest of the last 30 days | [Frandsen 2025](https://doi.org/10.1136/bjsports-2024-109380) |
| Before a race, 40 to 60% less volume at the same intensity | [Bosquet 2007](https://doi.org/10.1249/mss.0b013e31806010e0) |
| Strength work helps running | [Blagrove 2018](https://doi.org/10.1007/s40279-017-0835-7) |

> This is a personal tool, not medical advice or a replacement for a coach.

## The versions

![Bar chart of the lines added in eleven versions, in three stages: MVP, with 1392; test and complete, with seven versions from 19 to 347; and style it, with 709 in the redesign and two fixes.](./08-versiones.jpg)
*The eleven October versions, from the Git history. Lines measure how much changed, not how much it improved.*

**1. The MVP.** The first version did the minimum needed to take it to the gym: log sets, build templates, enter runs and exchange the plan with Claude. It was almost all text.

**2. Test and complete.** Trying it out revealed what only shows up in use. It started slowly, I had to copy data that was already on Strava, and the intervals did not reach the watch. The Claude side changed too: the rules moved to a Project, at first mixed with my profile and the next day separated. The method stays fixed and personal data travels with each request, so changing gym no longer means touching the Project.

**3. Style it.** Only once it worked the way I wanted did I deal with how it looked: exercise drawings, a muscle map and a full redesign.

![Four screens compared: the equipment list and a workout in the first version, text only, and the same screens in the late October version, with drawings.](./09-antes-despues.jpg)
*The same screens and the same data, four days apart.*

The biggest change was setting up the gym. Before, machines had to be typed in, with their weight step. Now they are picked by tapping a drawing, and the step is asked the first time the machine is used, which is when you have it in front of you.

![Three screens: the grid for picking machines by muscle group, the list of feasible exercises, and the question about the weight step.](./10-catalogo.jpg)
*From the catalogue to the workout. By default, only exercises that can be done with the chosen machines appear.*

**4. Open it to others.** In December I added English, automated tests and an install notice. The history does not split when the language changes: the app knows that "Jalón al Pecho" and "Lat Pulldown" are the same exercise.

![The same workout screen in Spanish and in English, with the same history and the same suggested load.](./11-idiomas.jpg)
*The same workout in both languages.*

## What went wrong

- **The phone mixed versions.** GitHub Pages allows copies to be kept for ten minutes, and the app could end up with new and old files at once. Now it downloads everything bypassing that copy, reloads itself and shows its version.
- **Safari and the installed app do not share data.** Strava's authorisation returns to Safari, and the app never finds out. The way out was to show the code so it can be pasted by hand: less elegant, but it works.
- **Runs arrived without a type.** Neither Runna nor the watch fills in that field on Strava. The app infers it from the name: "Tempo", "Long Run", "Intervals".
- **The catalogue could not live in the repository.** RepDB's licence allows using it in an app, but not republishing it as a dataset. Half an hour after adding it I took it out: now the phone downloads it from RepDB's site, and it grew to 701 exercises along the way.

## How we built it

This is a Vibe Code project: I define what I need and decide, and Claude Code writes the code. Every version was committed to Git with the reason for the change, and that is where this story comes from.

The choice was no frameworks and no build step: what is in the folder is what gets published. Each file has a single responsibility and comments, in Spanish, that explain the why, so it can be picked up again later.

## Status

| Status | What |
|---|---|
| Done | Set-by-set logging, templates, weekly plan with Claude, exercise catalogue, Strava import, Apple Watch recipe, Spanish and English, offline use, backup and automated tests |
| Limits | Data does not sync between devices, and each person sets up their own Strava connection |

Status as of 26 December 2026.

## How to install it

![QR code that opens the app, with three steps: open in Safari, tap Share and choose Add to Home Screen.](./12-instalar.jpg)
*From a computer, scan the code with your phone's camera.*

**If you are reading this on your phone, [open the app here](https://brunofrankenstein.github.io/gym/).** It is free and needs no account.

1. On the iPhone, open it in **Safari**.
2. Tap **Share** and then **Add to Home Screen**.
3. Always open it from the icon: that way it works offline and the iPhone does not clear the data.
4. In **Gym**, create yours and tap the machines it has. Then, in **Claude**, request the first plan.

I built it for the iPhone. On Android it should install from the Chrome menu, but I have not tested that. The data stays on your phone and I cannot see it; exporting a backup every so often is a good idea.
