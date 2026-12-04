# AI Vision Inspection of Drone Imagery for Solar Panel Damage

![Overhead drone image of a commercial rooftop solar array](images/array-1.jpg)

*One of the drone frames used. Photos are cropped to the panels and the edges are blurred to protect the client's site.*

---

> **In short:** I built an AI vision workflow that analyses drone imagery of commercial solar installations to find damaged panels and produce inspection reports, used across **20 sites**. Instead of asking a vision model "how many panels are damaged?", the workflow makes it work like a trained inspector: map the panel grid first, scan it row by row against a fixed list of faults, grade each one by severity and confidence, and return a short replacement list the operations team can act on.

---

**Context:** a commercial solar installer and maintenance company in Australia, June 2026. The Chief Operating Officer asked whether AI could analyse drone photos of rooftop arrays with damaged panels and tell the team which panels needed replacing and where they were.

The code, client data and full imagery are confidential, so this is an anonymised case study: the problem, the method, and the design decisions behind it.

---

## 🧩 The problem

After damage to a rooftop array, the team needs two answers fast:

1. **How many panels must be replaced?** So replacements can be ordered.
2. **Exactly where are they?** So the repair crew goes straight to the right modules.

Checking every panel by eye across dozens of overlapping drone photos is slow and easy to get wrong. The imagery was overhead true-colour (RGB) photos, each showing roughly 30 to 50 panels in a grid on a metal roof.

## ⚠️ Why this is harder than it looks

| Challenge | What goes wrong |
|---|---|
| **Geometry** | Drone angle and lens bend straight rows slightly. Panels at the frame edge are only partly visible, and the same panel can appear in two overlapping frames. |
| **Many fault types** | Damage covers cracks, broken cells, delamination (layers separating), frame damage, discolouration, hotspot burn marks, snail trails and localised soiling. |
| **False alarms** | Even dust over the whole array, shadows from roof fixtures, and glare that changes from panel to panel all look like faults in an RGB photo. |
| **Model hallucination** | Asked a vague question, a vision model gives a confident but unreliable count and can describe damage that isn't there. |

![Glare bands across a solar array](images/array-2-glare.jpg)

*Glare bands vary across the array. The workflow tells the model explicitly not to flag these as faults.*

## 🛠️ How it works

The core of the workflow is a structured inspection prompt for a vision-capable large language model (Claude). It runs in four ordered steps:

**1. Orient.** Before looking for damage, describe the array: roughly how many panels, the rows-by-columns layout, the camera angle, and which panels are only partly in frame (these are excluded from the count). Every later reference, such as *"row 3, 4th from left"*, is then tied to a real grid position.

**2. Scan systematically.** Go row by row, top to bottom, and check each panel against a fixed fault list:
- *Physical:* cracks, shattered or broken cells, delamination, bent or damaged frames
- *Surface:* discolouration, hotspot burn marks, soiling on one panel only, snail trails
- *Do not flag:* even dust over the whole array, shadows, normal reflection differences

**3. Report in a fixed format.** For each flagged panel:

```
Panel [number] — [row, column or location, e.g. "row 3, 4th from left"]
Damage type: [specific issue from the list]
Severity:    Minor / Moderate / Severe
Confidence:  High / Medium / Low (based on image clarity at that spot)
```

Then a summary: panels assessed, panels flagged for replacement, panels flagged for monitoring only, and any areas where image resolution was too low to judge.

**4. Prioritise.** List only panels rated **Moderate or Severe** with **High or Medium confidence**. This is the "replace now" list. Everything else becomes "get a closer look".

![A regular grid of solar panels](images/array-3-grid.jpg)

*A regular grid like this lets the model give every panel a row and column before it looks for faults.*

## 💡 Key design decisions

- **The order of the steps is there for accuracy, not cost.** Making the model count and map the grid first stops it miscounting and inventing panels. The structure was built so it wouldn't hallucinate or count wrongly, not to cut token use.
- **Confidence is a filter.** Uncertain calls at the blurry edges of a frame go to a second look instead of triggering a replacement order.
- **RGB and thermal stay separate.** A hotspot in a thermal (infrared) image is a bright cell on a cool background. In an RGB photo it's a burn mark or discolouration. Mixing the two rules creates noise, so thermal imagery gets its own variant.
- **Tested with the person who uses it.** The COO ran the first version on real imagery and said it needed more guidance. That feedback went straight back into the instructions.

## 📈 Impact

- **20 sites** inspected with the workflow, each producing an inspection report
- **Decision-ready output:** a prioritised replacement list instead of a pile of photos
- **Fewer false alarms:** dust, shadows and glare are excluded by design, and low-confidence calls are separated from "replace now"

## 🔭 What I learned and what's next

- **Know the tool's limits.** A vision language model can locate and describe faults in words, but it can't draw boxes on the photo. For marked-up images at scale, the next step is a trained object detector (e.g. YOLO via Roboflow) or an OpenCV script.
- **Location needs georeferencing.** "Row 3, column 4" only means something inside one photo. Using the drone's GPS metadata, or stitching frames into an orthomosaic (one map-accurate image), would give each flagged panel real coordinates and remove double counting between frames.
- **Accuracy needs ground truth.** To measure how often the model is right, label a sample of panels checked on the roof and measure precision and recall.

## 🧰 Tools

Claude (vision), structured prompt design, drone RGB imagery. Next iteration: YOLO / Roboflow, OpenCV, orthomosaic georeferencing.
