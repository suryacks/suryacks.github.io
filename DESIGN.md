# DESIGN.md — suryacks.github.io

## Discovery
- Artifact: personal portfolio for an ML inference / systems engineer looking for internships.
- Audience: engineers and recruiters at inference and AI-infra teams. Primary action: read the work, open the resume, email.
- Adjectives: precise, engineered, quiet, honest, technical.
- Essence: instrument-grade engineering.

## Aesthetic and signature move
- Direction: a dark engineering datasheet. Text on the left, one live 3D point cloud on the right that becomes each piece of work as you scroll.
- Signature: every entry ends in the numbers it is about, as a small right-aligned figure table, and the cloud is the figure for that entry. The caption describes what is drawn.

## Typography
- Display: General Sans 500 (Fontshare). Body: Switzer 400/500 (Fontshare).
- Scale ratio 1.333 on 17px: 13 / 17 / 22.7 / 30.2 / 40.3 / clamp(44–72).
- Numbers use tabular figures. No serif display, no mono labels, no all-caps eyebrows.

## Color (OKLCH)
| role | value |
|---|---|
| bg | oklch(0.15 0.012 245) (#0B0E13) |
| surface | oklch(0.19 0.014 245) |
| fg | oklch(0.95 0.006 245) |
| muted | oklch(0.72 0.02 245) |
| faint | oklch(0.48 0.02 245) |
| border | oklch(0.27 0.016 245) |
| accent | oklch(0.76 0.12 232), azure, kept outside the indigo band |
The point cloud uses the same pair: azure for dim points, off-white for bright ones.

## Craft rules
- Hairline borders only, no shadows, 4px radius on the one filled button.
- Section labels (Work, Projects, Open source) are small muted text under a short rule; entries are h3.
- Motion: points morph over ~1.8 s between scenes; UI transitions under 300 ms, ease-out cubic-bezier(.2,.7,.2,1). Reduced motion slows the cloud and disables smooth scroll.
- Bloom is low (0.28) so points stay crisp; no glow haze. The canvas clears black and a final pass lifts it to bg, because bloom amplifies a non-zero clear color.
- Hero is deliberately bare: name, "CS @ Cornell · ex-AWS", links, anchored bottom-left. Clicking the model sends a token.
- Copy is plain and short; no slogans.
- Mobile: the cloud shows above the hero and dims behind later text; captions hidden, top nav stays.

## Slop audit (2026-12-06)
Removed: Instrument Serif + Geist, an indigo-band blue (#5B8CFF, hue ~264), pure #000, bloom haze, blue eyebrow kickers, dot nav, an identical template per section.
Passes: distinct display/body pairing, one accent, figures right-aligned in tabular numerals, visible focus, labelled input, no console errors.

## What a good personal site does (research, 2026-12-06)
- Reviewers spend seconds to about a minute: who you are and your strongest work must be visible immediately. The hero is name, one line, links.
- Every claim should point at proof (code, demo, write-up). Open-source PRs link out; projects without public code say nothing they can't back up.
- Mobile is checked as often as desktop. Text must read without WebGL; the page degrades to plain text.
- Keep it current: dates match the resume, stale items removed.
- Shared links need a preview card: og:title, og:description, og:image (og.png, 1200x630).
- Writing is the strongest differentiator; a short write-up per project (e.g. pios roofline profiling) would add the most.

## Changelog
- 2026-12-06: polish pass. faint raised to L 0.60 (4.6:1, was 3.0:1); contact screen closes the page and returns to the torus; section rules match the 420px figure tables; canvas fades in after its first frame; top bar gets a background fade so scrolled text never collides with nav; email scales with viewport on phones; larger points on phones.
- 2026-12-06: immersion pass. Scroll velocity spins the model and speeds its animation, then eases back; cursor tilts it (parallax); far points fade with depth; a sparse dust layer drifts around the scene; camera breathes out during morphs; section text staggers in once and spec numbers count up once. Reduced motion disables spin, tilt, breathing, stagger offsets and count-up.
- 2026-12-06: section tracking moved from IntersectionObserver to a per-frame center check (fast scrolls could skip a section and leave the previous model up). Activity color: points above intensity ~1 shift toward amber oklch(0.8 0.13 60), so warm always means "active". Flat scenes (reduction tree, RAG pages) sway around a home angle instead of orbiting; scroll spin is capped and decays. N raised to 12000/6000; globe gains great-circle rollout arcs from Seattle. Favicon: 16 experts in a ring, top-2 lit (white + amber).
- 2026-12-06: color and detail pass. Each section now has its own palette (two base tones + a hot activity color), crossfaded on the GPU; the page accent (section labels, caption titles, link underlines) follows it: MoE azure/amber, AWS teal/orange, diffusion violet/magenta, RL green/yellow, CEV Cornell red, RAG gold, pios raspberry/lime, quadruped blue/LED green, open source CUDA green. A 2,200-point background particle field (azure, ice, amber, teal, violet, rose, lime) drifts and parallaxes with scroll, with a few large out-of-focus ones. Morphs take ~1.2 s; scroll no longer spins models. Models gained structure: expert tile outlines (torus), atmosphere rim (globe), queue rings and packet trails (RL), roadside posts (CEV), a 4-core chip fed by the weight stream (pios), lane-value bars (reduction). Hero line adds May 2028.
- 2026-12-06: three new scenes. Diffusion: hierarchical patch diffusion (noise -> coarse 5^3 blocks -> 8 patches split across GPUs, each refining 11^3 -> fine in parallel -> halos blend as patches rejoin; 12 s loop). RAG: HNSW-style layered nearest-neighbor graph; a query drops in, walks greedily per layer, descends, lights its top 7 chunks. Quadruped: chamfered body, vent slots, battery straps, stereo camera pair, servo horns, knees, feet; it sees an obstacle, draws a dashed planned path on the floor and steers (yaw + lateral shift) around it, alternating sides.
- 2026-12-06: polish pass. Mobile legibility: stronger veil from 30% down, soft bg-colored halo behind text, models sit higher and smaller. Desktop: a left-edge section rail (one tick per section; current tick long, in the section accent, clickable), an accent underline under the active nav link, denser header backdrop. Vector search brighter at rest; typed arrays instead of per-frame string keys. Quadruped's detour widened (min 0.11 clearance from the obstacle, checked numerically). Adaptive quality: if the first 120 frames average under 42 fps, drop to 1x pixel ratio.
- 2026-12-06: pios.html, a long-form write-up (same tokens, raspberry accent, 700px measure, inline SVG chart of decode speed vs the bandwidth ceiling). Every figure traced to the pios repo's README/commits or the resume; the SD-card speed is omitted because the README (47 MB/s) and resume (~91 MB/s) disagree. Linked from the pios section as a proof row.
- 2026-12-07: MoE load-balancing section (role line "Group project, Cornell"; no course number or team size per user) (#moe, scene 9, cyan palette, nav group Projects), described as group work. Scene: 128 experts as towers on 4 GPU boards, per-GPU load bars (red when overloaded), tokens arcing from their GPU to the chosen expert; every 9 s EPLB-style greedy placement moves experts and the bars even out. Figures from the team's Dec 2 routing report.
- 2026-12-09: DreamZero section (#dreamzero, scene 10, copper/sand palette with a mint planned path, nav group Projects): a 4-joint point-cloud arm executes 24-waypoint action chunks; each 1.6 s chunk's planned end-effector path is lit ahead of the gripper and re-planned. Figures from the dreamzero-4070 repo's results/speed_4070.md and the 24-episode DROID validation; repo is private, so no link. Open source: added merged Qualcomm GenieX #1726 and unsloth-zoo #2749; merged PRs grouped first.
- 2026-12-10: DreamZero one-step timing updated to the combined-pass result (1.1-1.3 s per chunk, 1.6 s average with session resets).
- 2026-12-10: DreamZero: real-time result (1.25 s per 1.6 s chunk, 97% within budget); dropped the distillation mention.
- 2026-12-10: DreamZero: closed-loop MolmoSpaces Pick row (one step 22% vs 5 steps 22%, 50 episodes).
