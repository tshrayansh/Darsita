[Gallery](#gallery) [01](#d01) [02](#d02) [03](#d03) [04](#d04) [05](#d05) [06](#d06) [07](#d07) [08](#d08) [09](#d09) [10](#d10) [Previous](#d02) [Next](#d04)

# Ten design samples

Same content in every sample (an illustrative sample project). Only the visual design changes. Open one to read it as a full page; use the bar at the top to move between samples.

1. [01](#d01)

   ## [Classical Scientific Publication](#d01)

   Journal article: centred title, abstract-style metadata, justified single column, numbered sections.

   Type: Source Serif 4 `#FFFFFF #111111 #7A1F1F`
2. [02](#d02)

   ## [Modern Editorial](#d02)

   Magazine-like: metadata in a quiet left margin, serif headings over humanist sans text.

   Type: Source Serif 4 + Source Sans 3 `#FBF8F1 #1D1B18 #2F4A6B`
3. [03](#d03)

   ## [Minimal Swiss](#d03)

   Strict grid: section titles hang in a left column, flush-left ragged type, heavy top rules.

   Type: Helvetica Neue / Arial `#FFFFFF #000000 #C8102E`
4. [04](#d04)

   ## [University Research Institute](#d04)

   Institutional: accent band, white page on pale grey, sidebar facts, serif headline.

   Type: IBM Plex Serif + IBM Plex Sans `#F3F4F6 #1B1F24 #1F3A5F`
5. [05](#d05)

   ## [Contemporary Academic](#d05)

   Sticky contents at left, one sans family, compact inline metadata.

   Type: Source Sans 3 `#FFFFFF #1A1C1E #1B5E63`
6. [06](#d06)

   ## [Classic Typography](#d06)

   Book page: centred title, small-caps headings, indented paragraphs, cream paper.

   Type: Libre Baskerville `#F8F3E6 #26211B #5B3A29`
7. [07](#d07)

   ## [Minimal Technical Journal](#d07)

   Documentation layout: contents left, text centre, facts right, monospace labels.

   Type: IBM Plex Serif + Sans + Mono `#FAFAF7 #1C1D20 #2A4D8F`
8. [08](#d08)

   ## [Scandinavian Minimalism](#d08)

   Light weights, narrow measure, very generous spacing, muted sage accent.

   Type: Helvetica Neue / Arial Light `#F7F6F3 #2B2B2A #6B7F72`
9. [09](#d09)

   ## [Data-Centric Editorial](#d09)

   Wide page where the figure and table span the full width; text stays narrow.

   Type: Source Serif 4 + Source Sans 3 `#FFFFFF #17191C #1F5FA8`
10. [10](#d10)

    ## [Timeless Professional](#d10)

    Georgia text under bold Arial headings, left-aligned, plain rules, navy accent.

    Type: Georgia + Arial `#FAFAF8 #1A1A1A #1B365D`

Computational model · agent-based simulation

# FearFlow: how alarm responses may spread through a zebrafish shoal

A two-dimensional agent-based model in which alarm-related information spreads through a shoaling group by chemical and by visual or social cues.

Author

Shrayansh Tiwari

Status

Public repository, in development

Language

Python

Model type

Couzin-style interaction rules

Repository

[github.com/tshrayansh/FearFlow](https://github.com/tshrayansh/FearFlow)

1. [Overview](#)
2. [Research question](#)
3. [Methodology](#)
4. [Data and inputs](#)
5. [Results and findings](#)
6. [Technical information](#)
7. [Limitations](#)
8. [References](#)

## 1 Overview

Zebrafish shoals respond to threat as a group. FearFlow asks how an alarm that begins with one individual can reach the rest of the shoal, and how the route it takes depends on the cue involved.

The simulation places agents in a two-dimensional arena where they follow social interaction rules. Alarm-related responses are then introduced under different cue conditions, so the spread through the group can be compared across scenarios.

## 2 Research question

How do group spacing, movement and polarisation change when alarm information spreads through chemical cues compared with visual or social cues?

## 3 Methodology

Each agent updates its heading from neighbours inside zones of repulsion, alignment and attraction, following the family of models introduced by Couzin and colleagues\[1\]. An alarmed agent changes its own behaviour and passes the alarm on through one of two cue scenarios.

In the chemical scenario, alarm substance released by an alarmed agent persists in the environment and alarms agents that encounter it\[2\]. In the visual or social scenario, an agent becomes alarmed after observing the altered movement of neighbours. Each scenario is run repeatedly from random starting positions and compared on the same outcome measures.

## 4 Data and inputs

The model takes no empirical dataset. Inputs are simulation parameters: group size, zone radii, speed, turning rate, cue persistence and alarm response strength. Outputs are time series of agent positions, headings and alarm states, from which spacing, polarisation and the fraction of alarmed agents are computed.

## 5 Results and findings

Illustrative content. The curves and values below are invented to demonstrate layout and are not simulation output or research findings.

**Figure 1.** Fraction of agents alarmed over time under two cue scenarios (illustrative data, 50 runs per scenario).

**Table 1.** Summary measures per scenario (illustrative values).

| Scenario | Runs | Time to 50% alarmed (steps) | Mean final polarisation |
| --- | --- | --- | --- |
| Chemical cue | 50 | 148 | 0.61 |
| Visual / social | 50 | 92 | 0.54 |

In this illustration, the visual or social scenario spreads alarm sooner while the chemical scenario spreads it more slowly but more completely. Real results would replace both figure and table.

## 6 Technical information

The model is written in Python. Agents hold a position, heading and alarm state, and every agent is updated once per time step.

```
for each time step:
    for each agent:
        neighbours = agents within interaction zones
        heading = combine(repulsion, alignment, attraction)
        if alarmed: heading = alarm_response(heading)
    update positions and alarm states
```

## 7 Limitations

FearFlow is a conceptual model and has not been validated against experimental zebrafish data. Its outputs show what the model rules produce, not what real shoals do. Results depend on parameter choices that have not yet been tied to measurements.

## 8 References

1. Couzin ID, Krause J, James R, Ruxton GD, Franks NR (2002). Collective memory and spatial sorting in animal groups. *Journal of Theoretical Biology* 218(1):1–11. doi:10.1006/jtbi.2002.3065 *(unverified; not yet checked)*
2. Speedie N, Gerlai R (2008). Alarm substance induces behavioral responses in zebrafish (*Danio rerio*). *Behavioural Brain Research* 188(1):168–177. doi:10.1016/j.bbr.2007.10.031 *(unverified; not yet checked)*