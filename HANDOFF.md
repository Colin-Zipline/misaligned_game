# MISALIGNED — Project Handoff Notes

## Project Overview

**MISALIGNED** is a Twine SugarCube 2.0 interactive fiction experience dramatizing real data from "The 2026 State of Retail Communication and Execution Report" (227 retail leaders surveyed, Sept–Nov 2025). Players spend one day as Emily Lane, a 5-year retail store manager, navigating the gap between HQ directives and on-the-floor reality.

**Core statistic (the story's spine):** HQ rates their own communication understanding 9.13/10. Stores rate HQ at 5.67/10. The story *is* that gap.

---

## Files

| File | Purpose |
|------|---------|
| `misaligned.twee` | Master source — all passages, logic, CSS, widgets |
| `misaligned.html` | Compiled build — open in any browser to play |
| `CLAUDE.md` | SugarCube 2.0 coding standards and conventions for Claude |
| `Misaligned-The-2026-State-of-Retail-Communication-and-Execution-Report.pdf` | Source research document |
| `.claude/settings.local.json` | Claude Code tool permissions (PDF extraction, Tweego, web) |

**To recompile after edits:**
```
tweego -o misaligned.html misaligned.twee
```

---

## Story Structure (5 Acts)

| Act | Time | Key Passage(s) |
|-----|------|---------------|
| 1 — Pre-Opening | 6:47–8:00 AM | `Loc_Break_Room_Morning`, `Loc_Email_*`, `Loc_Email_Priority` |
| 2 — Store Opens | 8:00–10:30 AM | `Loc_Store_Opening`, `Loc_Staff_Crisis_*`, `Loc_Truck_Arrival` |
| 3 — The Floor | 10:30 AM–12:15 PM | `Loc_Floor_Morning`, `Loc_Floor_Customer`, `Loc_Floor_Jess`, `Loc_Floor_James` |
| 4 — The Call | 12:15 PM | `Dia_Jeremy_Opening`, `Dia_Jeremy_Smooth`, `Dia_Jeremy_Honest` |
| 5 — Afternoon & Endings | 12:43–5:30 PM | `Loc_Post_Call`, `Loc_Feedback_Form`, `Loc_Closing_Time`, `End_*` |

---

## State Variables

### `$player` object
```sugarcube
{ name: "Emily", role: "Store Manager", experience: 5 }
```

### `$day` object (the core meters)
```sugarcube
{ stress: 25, morale: 65, tasksTotal: 5, tasksDone: 0, hqRating: 50, honesty: 0, phase: "pre-opening" }
```

### `$flags` object (story tracking)
```sugarcube
{
  displayRead, promoRead, trainingRead,   // emails opened
  displayDone, customerFixed, jessHelped, // tasks completed
  staffShort, calledDistrict,             // staffing crisis
  beenHonest, jeremyTold, feedbackSent,   // honesty/escalation path
  toldAboutStaffing
}
```

---

## Widget Macros (defined in `Sys_Widgets`, tagged `widget`)

| Macro | Effect |
|-------|--------|
| `<<stress _n>>` | Increase stress by n (cap 100) |
| `<<calm _n>>` | Decrease stress by n (floor 0) |
| `<<boost _n>>` | Increase team morale by n |
| `<<drain _n>>` | Decrease team morale by n |
| `<<hq_up _n>>` | Increase HQ confidence by n |
| `<<hq_down _n>>` | Decrease HQ confidence by n |
| `<<task>>` | Increment `$day.tasksDone` |
| `<<checkfail>>` | Test thresholds; auto-route to fail endings |

---

## Endings

| Ending | Trigger | Title |
|--------|---------|-------|
| `End_Burnout` | `$day.stress >= 85` | "THE GAP" |
| `End_Morale_Collapse` | `$day.morale <= 30` | "EMPTY FLOOR" |
| `End_HQ_Meltdown` | `$day.hqRating <= 30` | "AUDIT" |
| `End_Survive` | Default (no thresholds crossed) | "ANOTHER DAY" |
| `End_Change` | `($flags.beenHonest && $flags.feedbackSent) OR ($day.honesty >= 3 && $flags.jeremyTold)` | "THE SIGNAL" |
| `Sys_Credits` | Accessible from any ending | Credits + research data |

**Thematic note:** Bad endings are *system* failures, not character failures. Emily doesn't fail — the gap does.

---

## Passage Naming Conventions

| Prefix | Use |
|--------|-----|
| `Loc_` | Locations/scenes |
| `Dia_` | Dialogue passages |
| `Sys_` | System/meta (widgets, credits) |
| `End_` | Ending states |

**Tags:** `scene`, `widget`, `dia`, `noreturn`, `stylesheet`

---

## Key Characters

| Character | Role | Story Significance |
|-----------|------|--------------------|
| Emily Lane | Protagonist | Player character |
| James Kenler | Shift Lead | May give notice (morale failure trigger) |
| Jess Hewlett | New associate (3 weeks) | Represents vulnerable new staff |
| Dan Parker | Stockroom Lead | Calls in sick → staffing crisis |
| Jeremy Wallace | Regional VP | Perceives 9.13/10 understanding; the "gap" made human |
| Colin Loughran | District Manager | Escalation target |

---

## Coding Standards

See `CLAUDE.md` for full SugarCube 2.0 standards. Short version:

- Wrap macro chains in `<<nobr>>...<</nobr>>` or use `\` to suppress whitespace
- Use `_temp` variables for passage-local logic; `$story` vars for persistent state
- Use `<<checkfail>>` at the end of any passage that changes stress/morale/hqRating
- All new passages should follow `Prefix_Location_Detail` naming

---

## Project Status

**Complete.** All 5 acts are playable. All 5 endings are functional. CSS/branding is finalized (Zipline palette: indigo `#1C0067`, pink `#FF207F`, purple `#A303FF`).

No known bugs or incomplete branches as of last session.
