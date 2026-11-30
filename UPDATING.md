# Updating the BME Online Landscape App

Two files drive everything. `landscape-scan.md` is the written research document and the source of truth for prose, sourcing, and verification status. `data.json` is the machine-readable extract that the app reads. `index.html` reads `data.json` and nothing else.

Rule: never edit `data.json` without making the same change in `landscape-scan.md`, and never let a figure into `data.json` that isn't in the scan. The point of the pair is that every number in the app traces back to a sourced line in the document.

## Monthly refresh, short version

Open a new chat in the Online BME Masters project, attach `landscape-scan.md`, and ask for a delta scan rather than a fresh one. The delta prompt is below. Then apply the changes to both files and push.

## Monthly refresh, step by step

**1. Delta research.** New chat in the project, attach `landscape-scan.md`, use the delta prompt at the bottom of this file. Opus at medium effort is right for this one, because it is live research rather than code generation. Expect a changed-items list, not a rewritten document.

**2. Update the scan.** Apply the deltas to `landscape-scan.md` by hand or by asking Claude to produce edited sections. Keep the verification tags honest: anything the refresh found but didn't link gets marked "second pass" or "unverified," not "linked."

**3. Regenerate or patch `data.json`.** For a handful of changes, edit the JSON directly; the fields are plain. For a large batch, attach both the updated scan and the current `data.json` and ask Claude to output a new `data.json` that preserves every existing `topicDepth` rating unless the scan's text changed for that program. The depth ratings are the part you've hand-corrected, so protect them.

**4. Check and push.** Open `index.html` locally, confirm the program count and that no card shows "undefined," then commit with a dated message and push.

## What usually changes month to month

Tuition pages update on an academic-year cycle, so most cost changes land in spring and summer. Announced programs are the live ones to watch: Michigan's AI+ BME MEng (Fall 2027 start, Winter 2027 certificate, online timing unconfirmed), Yale's medical AI master's (first applications early 2027), and Florida's AI in biomedical and health sciences. New entrants tend to surface as university news releases rather than catalog changes, so the delta prompt searches announcements specifically.

## Fields in data.json

Check this list against data.json whenever the schema changes — it went stale once already during the initial build.

Each program object: `id`, `name`, `university`, `degree`, `category` (direct, adjacent, residential-signal, pathway-signal, absent), `format`, `credits`, `courses`, `totalCost`, `costHigh`, `costNote`, `costByTier`, `perCredit`, `costYear`, `costSourceUrl`, `deliveryModel`, `launch`, `status` (linked, second-pass, aggregator, unverified), `sourceUrl`, `city`, `state`, `admitting`, `admissionStatus`, `fullTimeFeasible`, `lastVerified`, `notes`, and `topicDepth`, an object keyed by the thirteen subfields with values 0 to 3 or null.

`courses` is a count of courses and is never converted to credits. `costHigh` is a second, higher price tier where the scan gives one, and `costNote` says what the two prices are (for Purdue, "resident table vs higher tier").

`costByTier` lists every published price for a program by name, for example `{"in-state": 16191, "out-of-state": 39836}` for Florida or `{"resident table": 34170, "higher tier": 43770}` for Purdue. Use null when there is only one price. Every value must be a figure that appears in the scan; don't compute a tier the scan doesn't state. `totalCost` stays the single figure the cost views use, normally the lowest tier.

`costSourceUrl` is the page the cost figure came from, when that differs from the program page in `sourceUrl` (a bursar or tuition page, for example). The traceability rule applies to both: the figure traces to `costSourceUrl`, the program facts to `sourceUrl`.

`costYear` is the academic year the cost page names, such as "2026-27". Use the text "not stated" when the official page gives no year, and leave it null only when nobody has checked. The two mean different things.

`status` is the verification tag. "unverified" means the scan couldn't confirm the row's key claim on any official page it read, such as FAU's online status or a program known only from a headline.

`admitting` defaults to true; set it false for programs the scan says are not currently enrolling, and exclude those from cost views and competitor scoring. Category `absent` marks universities checked and found to have no online BME program; those rows stay out of the heatmap and all scoring.

`admissionStatus` says more than `admitting` can: "admitting", "not-admitting", "announced" (approved or open for applications but no cohort running yet, such as Michigan or Auburn), or "unknown". Keep the two consistent: "not-admitting" goes with `admitting: false`, and everything else with `admitting: true`. Absent rows use null for both.

`fullTimeFeasible` is "yes", "no" or "unknown": can a student finish at a full-time pace? JHU EP, Columbia and Yale are part-time by design. This field matters for the question of whether an online program could pull residential applicants.

`lastVerified` is the date (YYYY-MM-DD) a refresh last actually rechecked the row on its official page. Null means the row was carried forward from the September 2026 scan without a recheck. On each monthly refresh, update it only for rows you really rechecked.

New rows start with every `topicDepth` value null until you have rated them yourself. Draft ratings can come from published course lists, but they go in only after you've signed off.

Null means not published or not determined. Zero means the program genuinely doesn't cover it. Keep those distinct; the heatmap renders them differently and the distinction is the whole point of the white-space read.

## Delta prompt for next month

Paste this into a new project chat with `landscape-scan.md` attached.

```
Attached is my current landscape scan of online and hybrid master's programs in biomedical engineering and adjacent fields, last updated [DATE]. Do a delta check, not a new scan. I want what changed, not a rewritten document.

Check, in this order:
1. Announced programs in the scan: Michigan's MEng in AI Engineering BME concentration (start date, whether the online option is confirmed), Yale's MHS in Medical Artificial Intelligence, and Florida's MS in AI in Biomedical and Health Sciences. Have dates, formats, or costs firmed up?
2. Tuition and credit changes at every direct competitor listed. Check the official bursar or program page for the current academic year.
3. New entrants: search university news releases and catalog changes from the last [N] weeks for newly announced or newly launched online or hybrid master's in biomedical engineering, bioengineering, medical device engineering or development, medtech innovation, digital health engineering, AI in medicine from an engineering school, and regulatory science with a device track.
4. Programs that stopped admitting, paused, or closed.
5. Any item the scan flags as unverified or "second pass" that you can now confirm with an official page link, especially Colorado State, Florida Atlantic, Louisville, and Minnesota's Medical Device Innovation MS.

Output a changed-items list only. For each: program, field, old value, new value, source link, and whether this changes the scan's conclusions about price bands or white space. If nothing changed for a program, don't list it. Never invent a citation; if you can't verify a figure, say so rather than estimating.
```
