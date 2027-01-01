# Moiré Stretch Strap for Placing, Dosing and Stopping Nerve Stimulation in Cerebral Palsy

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Neuromodulation](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=neuromodulation)

---

### Why We Invented This Technology
An estimated 50 million people live with cerebral palsy, most of them in low- and middle-income countries. Widely cited reviews suggest about three in four have pain and about one in four cannot talk, so many children with painful, tightening muscles cannot say that they hurt or that a treatment is hurting them (these figures are from background knowledge; my one search did not confirm them). If nothing changes, stiffness can progress to fixed joints, hip displacement, broken sleep and harder daily care. What families use now is stretching, oral baclofen or diazepam that can sedate, and botulinum toxin that needs repeat injections by trained staff and is often out of reach. The problem is newly approachable because low-cost skin-surface stimulators, small muscle and motion sensors, and early paediatric trials of non-invasive spinal stimulation now exist. The evidence is still mixed: a 2025 meta-analysis of five trials found no significant spasticity benefit from adding muscle stimulation after toxin injections, which makes knowing whether a given child is responding a central need.

### The Innovation
## Abstract
A carer hooks a printed strap under the child's forefoot and films it with a phone. Inside the strap, a steel flexure slides one line grating over another, turning pull force into large moiré fringes that stay readable when fast movement blurs the image. Foot and shin markers in the same frame give joint angle and the line of pull, so ordinary video yields ankle torque without electronics on the limb. The strap does three jobs. It shows which muscle a test pulse moves, sets a stimulation ceiling below that response, and measures speed-dependent stiffness before and after concealed active and sham sessions. Within 8–14 days the system returns Continue, Stop or Not Measurable, without needing the child to speak.

## Background & Prior Work
Families mainly use consumer TENS units judged by eye, clinic-set stimulation with Ashworth scoring, or the Exopulse Mollii suit. [US20200129118A1](https://patents.google.com/patent/US20200129118A1/en) already discloses setting stimulation just below a sensed twitch. [Phone-filmed pendulum tests](https://scindeks-clanci.ceon.rs/data/pdf/1451-4869/2018/1451-48691801029A.pdf) measure knee motion, not applied torque. Bar-On and colleagues (recalled) instrumented manual stretches in children using worn sensors. Moiré force indicators also exist (recalled). None of these uses one optical strap to choose the site, cap the dose and decide whether to stop.

**Incumbent and margin:** against the suit, this design costs about one-fortieth as much and adds a concealed, per-child stop verdict that neither the suit nor a TENS unit is known to provide.

**Basis:** suit [USD 6,000](https://interestingengineering.com/innovation/electric-body-suit-multiple-sclerosis-cerebral-palsy) (one news report); this kit USD 150 (estimate, excluding phone); 6,000 ÷ 150 = 40.

## Competitive Landscape & Strategic Edge
Suit makers sell whole-body coverage, TENS makers sell low price, and gait laboratories sell precise measurement. None is known to give a family all three things needed here: a verified site, a verified ceiling and a reason to stop. Evidence makes the last one important. In a [placebo-controlled crossover of 20 chronic stroke patients](https://www.frontiersin.org/journals/neurology/articles/10.3389/fneur.2021.706610/full), neither active suit frequency significantly changed Ashworth scores, so benefit should not be assumed for any individual. The blind spot is treating dosing and outcome measurement as separate products. A strap that already senses ankle force can do both, and its output is a mechanical signal rather than a carer's impression or a child's report.

## Core Concept
**1. The optical strap.** A webbing strap runs from a rigid forefoot plate, through an in-line gauge, to the carer's handle. The gauge is a parallelogram flexure with two full-hard 301 stainless leaves, each 58 mm long, 25 mm wide and 1.0 mm thick. Stiffness is k = 24EI/L³ ≈ 50 N/mm, giving 2.0 mm of travel at 100 N. Peak bending stress is 3Etδ/L² ≈ 345 MPa, well below yield, and a hard stop acts at 2.3 mm. A ball-detent coupling releases at 30, 60 or 100 N, chosen by body weight. The provisional torque cap is 0.2 N·m/kg, pending clinical review. For a 20 kg child with a 0.12 m lever arm, that equals 33 N, so the 30 N coupling is used.

The moving grating has a 1.00 mm pitch and the fixed grating 1.05 mm. They sit 0.1 mm apart behind a matte window at least 45 mm long. Their beat period is (1.00 × 1.05)/0.05 = 21 mm, and 1.00 mm of travel moves the pattern by one full fringe. Beside them is a **reference track**: the same grating pair and gap, but with both layers fixed. Subtracting its phase cancels viewing-angle parallax and zero error:

F = k · p · (φ_measure − φ_reference)/2π, where p = 1.00 mm

The phase is unwrapped frame by frame from the unloaded state. Reading to 1/50 fringe resolves 0.02 mm, or about 1 N.

**Why moiré rather than a printed pointer?** A 150°/s stretch moves the forefoot at about 0.31 m/s. At a 1/500 s exposure this smears the image by 0.63 mm along the strap. That cuts contrast of the 1 mm lines to about 46%, but leaves the 21 mm fringe at over 99%. The beat forms physically where the gratings overlap, before the camera blurs the image. Fast movement therefore suppresses the unwanted fine lines while preserving the force signal.

**2. Torque from one frame.** Square fiducials mark the shin band, foot plate and gauge. The phone stands side-on and films at 240 frames/s, at about 0.25 mm/pixel. Software fits the ankle centre from a slow movement, then calculates torque as force multiplied by the perpendicular distance from that centre to the visible line of pull. Force, angle and lever arm share one exposure, so sensor synchronisation is unnecessary. Hanging 5 L of water (49 N, plus the weighed container) from the strap checks calibration weekly. An error above 5% locks the system.

**3. Finding the place and ceiling.** The example target is the common peroneal nerve near the fibular neck, which activates muscles opposing a tight calf. The strap is hooked to a fixed point at about 8 N pretension, pulling the foot upward. A current-controlled stimulator with 5 × 5 cm electrodes delivers charge-balanced 200 µs pulses, starting at 2 mA with a hardware limit of 20 mA.

- Each current level uses a 63-chip maximal-length on/off sequence at 0.3 s per chip: 32 single pulses in 18.9 s. An LED flashes with each active chip, putting pulse timing in the video.
- Software correlates strap tension with the true code and its 62 circular shifts. A twitch is accepted only if the true alignment beats every shift at two consecutive 1 mA steps. This rejects most spontaneous movement, which does not follow the code.
- **The sign identifies the muscle.** An upward-foot twitch slackens the strap; a calf twitch tightens it. Foot-marker roll exposes excessive turning outward. The app says "move the pad forward", "move it back" or "site accepted".
- The first accepted level is the optical motor threshold, I_m. Treatment is limited to 0.8 × I_m at 100 Hz for 30 minutes. A five-second treatment train must cause no measurable pull; otherwise current drops by 1 mA and the check repeats.
- No valid twitch by 20 mA means **no treatment**, never a higher dose.

The phone sends the ceiling to the stimulator through coded screen flashes read by a photodiode, so no network is needed. The ceiling expires after seven days, after pad removal unless a quick twitch check passes, or if electrode impedance changes by more than 30%.

**4. Is stimulation causing distress?** Before the home trial, 16 blocks of 30 s are randomised, eight on and eight off, without telling the carer which is which. The carer taps the screen at any distress sign. Every tap stops output immediately, and three stops end the session. If distress starts in at least two more on-blocks than off-blocks, the result is Stop. This rule deliberately accepts some false stops.

**5. Is it helping?** Fourteen days form seven pairs, each containing one active and one sham day in random order. Sham ramps up for 30 s, then turns off behind identical indicators. The encrypted LED code tells the software the allocation; the app tells the carer only that allocation is hidden.

Before treatment and 10 minutes afterwards, the carer performs three slow stretches (10–20°/s), then three fast ones (target 150°/s, guided by a tone), at least 10 s apart. Fast trials outside ±20% of the child's day-one speed are rejected. Over the shared angle window:

V = mean[T_fast(θ) − T_slow(θ) − J·α] / (ω_fast − ω_slow)

J is estimated foot-and-plate inertia and α is angular acceleration. Subtracting slow torque removes gravity and most fixed-contracture resistance, isolating the speed-dependent part. Each day's stiffness result is ln(V_after/V_before). Each evening the still-blinded carer records an r-FLACC pain score.

**Decision rule.** After four pairs (day 8), stop if active days are no better than sham on either endpoint. After seven pairs, run an exact one-sided sign-flip test across all 128 arrangements. Continue only if stiffness or pain improves at p ≤ 0.025 and the other is not worse on average. Otherwise stop. If fast-minus-slow torque is below 0.3 N·m or fewer than five valid pairs exist, report Not Measurable and refer. The stimulator locks by default; only Continue unlocks it, for 30 days.

## Physics & Logical Feasibility
At 20 mA, each phase carries 4 µC, or 0.16 µC/cm² over 25 cm². With 200 µs in each phase at 100 Hz, RMS current is 4 mA, or 0.16 mA/cm², below the recalled 2 mA/cm² caution level in IEC 60601-2-10. A 40° stretch at 150°/s spans about 64 frames. Foot inertia contributes an estimated 0.1–0.2 N·m and is subtracted. Averaging should detect twitches near 0.2 N in a quiet limb (estimate).

Statistical sensitivity is limited. If daily log-change varies by 15% (assumption), seven pairs detect roughly a 27% stiffness reduction with 80% power; smaller benefits may be missed. Critical assumptions are adequate light, a tolerable passive stretch, a visible motor response and limited overnight carry-over. Carry-over would hide benefit and therefore bias the result towards stopping.

## Implementation Readiness & Key Constraints
All components exist: laser-cut spring steel, film-printed gratings, 240 frames/s phones and current-controlled stimulators. An estimated 24–30 month programme would cost USD 430,000:

- Gauge and footplate: $60,000
- Stimulator and electrical safety: $90,000
- Offline software: $90,000
- Bench and adult testing: $50,000
- Supervised paediatric feasibility study: $100,000
- Quality and regulatory preparation: $40,000

Bench work should compare torque with a reference load cell at 10–200°/s, targeting error below 1.5 N or 5%, whichever is larger. Adult tests should compare optical thresholds with electromyography. Unsupervised use must wait for paediatric evidence that carers can repeat stretches safely. The main dependencies are ethics approval, low-light performance and medical-device authorisation.

## Utility & Purpose
The invention serves children who cannot say "too strong", "wrong place" or "this is not helping". A twitch reveals location, a mechanical threshold limits strength, and concealed comparisons test benefit. Initial users would be families and community health workers supporting children with calf spasticity, after general clinical screening in person or remotely. The daily routine should take about 50 minutes, including 30 minutes of stimulation (estimate). A Stop verdict is useful too: it spares the child ineffective treatment and gives a referral clinic recorded torque, angle and pain trends. The system supplements positioning, therapy, medication and orthopaedic care; it does not replace them.

## Potential Applications & Impact
The same gauge could support wrist or elbow stretching with a different cuff, and adults with communication difficulties after stroke or brain injury. Clinics could use the strap without stimulation to track botulinum toxin, medication or splinting. Researchers could run inexpensive home trials with torque outcomes instead of ordinal scores.

As an enabling technology, its wider contribution is an image that carries its own force scale, geometry and treatment timing. Open gauge drawings and test files would let different workshops produce comparable measurements. If validated, pooled and consented results could show which children respond to stimulation, a question that average trial results often cannot answer. Long term, neuromodulation could shift from "continue unless someone objects" to "continue only when this person demonstrably benefits".

## Market/Adoption Feasibility (If Applicable)
Estimated volume parts cost is USD 70: stimulator $30, gauge $12, footplate and straps $12, electrodes $8, and phone stand and packaging $8. A USD 150 supply price leaves room for testing and distribution. Electrodes are the recurring expense. One kit can serve several children sequentially with cleaned hardware, personal electrodes and separate records. Phones lacking 240 frames/s are a barrier, so community programmes may need a shared handset. Adoption also depends on picture-based instructions, local-language audio and someone to contact after a Stop or Not Measurable result. Local workshops can make the strap; the stimulator should come from a qualified electrical manufacturer.

## Risk & Counterarguments
Fast stretching can hurt, and fragile bones may fracture. Recent fracture, severe osteoporosis, unstable hips or pain during slow movement exclude home testing. Implanted electronics, including baclofen pumps, broken skin, suspected clots and uncontrolled epilepsy require exclusion or specialist clearance. Electrodes never go on the neck, chest or head. Missed twitches could set the ceiling too high, hence the current cap, pull check and immediate stop. A child may feel active treatment and reveal allocation through behaviour, weakening carer blinding. Sham days delay possible benefit and need informed family consent. Critics may argue that reduced stiffness does not guarantee better function; the verdict therefore claims only stiffness or pain benefit.

## Open Questions & Future Research Directions
Key questions are how consistently carers perform fast stretches, how much daily stiffness varies, and whether 0.8 × I_m is comfortable and effective. Studies should test whether slower stretches retain enough signal for fragile children, and whether stimulation carry-over requires longer washout. Strap-based site selection should be compared with therapist placement. Later versions could replace sliding gratings with a moulded flexure, support low-frame-rate phones, or add a wrist cuff. An optional experimental version could adjust current automatically each day within the verified ceiling. Its risk is chasing random variation and mistaking it for benefit, so it should remain supervised and separate from the primary design.

## Novelty Threshold Justification
**Medium Novelty.** The closest identified prior art is [US20200129118A1](https://patents.google.com/patent/US20200129118A1/en), which covers sub-twitch intensity setting; that principle is not claimed here. Manual stretch instrumentation and moiré force display are also known separately. New relative to the identified art is the integrated mechanism: a stretch strap with a blur-tolerant moiré track and parallax-cancelling reference, whose *signed* coded tension change identifies the stimulated muscle, and whose same-frame torque later controls a concealed stop-by-default decision. Using one force path for placement, dosing and verdict removes separate sensors and synchronisation. The search was limited and is not a legal novelty opinion.

## References & Prior Art Checks
- Recalled: Bar-On et al., 2013, instrumented paediatric spasticity assessment; Takaki et al., 2010, moiré force visualisation; Malviya et al., 2006, r-FLACC; IEC 60601-2-10.
- Found by search: sources linked above and below.

**Prior art searched:**
1. "moiré fringe force gauge smartphone camera video measure joint torque and angle passive stretch spasticity assessment ankle caregiver home": [phone pendulum test](https://scindeks-clanci.ceon.rs/data/pdf/1451-4869/2018/1451-48691801029A.pdf); [elbow catch-angle study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6212511/).
2. "camera video detects muscle twitch motor threshold automatic electrode placement intensity calibration transcutaneous electrical nerve stimulation nonverbal child cerebral palsy spasticity patent": [US20200129118A1](https://patents.google.com/patent/US20200129118A1/en); [automated spinal stimulation calibration](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8623351/).
3. "Exopulse Mollii suit price cost cerebral palsy children spasticity randomized sham-controlled trial Modified Ashworth results": [price report](https://interestingengineering.com/innovation/electric-body-suit-multiple-sclerosis-cerebral-palsy); [stroke crossover](https://www.frontiersin.org/journals/neurology/articles/10.3389/fneur.2021.706610/full).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/moire-stretch-strap-for-placing-dosing-and-stopping-nerve-stimulation-in-cerebral-palsy)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-moire-stretch-strap-for-placing-dosing-and-stopping-nerve-stimulation-in-cerebral-palsy)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-moire-stretch-strap-for-placing-dosing-and-stopping-nerve-stimulation-in-cerebral-palsy)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Moir-Stretch-Strap-for-Placing-Dosing-and-Stopping-Nerve-Stimulation-in-Cerebral-Palsy.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Implementation-Guide-Moir-Stretch-Strap-for-Placing-Dosing-and-Stopping-Nerve-Stimulation-i.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Industry-Impact-Report-Moir-Stretch-Strap-for-Placing-Dosing-and-Stopping-Nerve-Stimulation.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/qJjPWL0U2fiMEvHtBv1v1XQAo5xnAyhnPAmJIN6wfR4)
- [View Implementation Guide on Arweave](https://arweave.net/JzAY1w0C1EzPrE8psEvly_2aQ-jrFZRuS6MpJtXSwe4)

**Suggested Citation:**
> Unpatentable.org (2027). *Moiré Stretch Strap for Placing, Dosing and Stopping Nerve Stimulation in Cerebral Palsy.* Defensive Publication Series.
> https://unpatentable.org/innovation/moire-stretch-strap-for-placing-dosing-and-stopping-nerve-stimulation-in-cerebral-palsy

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Neuromodulation",
  "published": "2027-01-01",
  "arweave_main_tx": "qJjPWL0U2fiMEvHtBv1v1XQAo5xnAyhnPAmJIN6wfR4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "JzAY1w0C1EzPrE8psEvly_2aQ-jrFZRuS6MpJtXSwe4",
  "value_unlocked": "$3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
