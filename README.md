# MediMatch – Medication Safety App

MediMatch helps nursing staff prepare and administer medication safely in **small hospitals** that have no complete closed loop medication management system.

Final project for the course **Digital Health Engineering and Entrepreneurial Innovation** (Winter semester 2026/27).

## The problem

- **26–53%** of medication errors in hospitals happen at the **administration** step (Baehr, 2018).
- **60%** of 332 surveyed nurses in Germany had been a "second victim" at least once, meaning personally affected by a critical event (Strametz et al., 2021).
- Only **6.9%** of German hospital beds were supplied with unit doses in 2024 (Schlosser et al., 2025).
- Barcode scanning combined with electronic records reduced administration errors, excluding timing errors, from **11.5% to 6.8%** in a US academic hospital (Poon et al., 2010). For hospitals without unit doses, the evidence is weak to moderate (Tan et al., 2024).

## How MediMatch works

1. **Select patient** – the nurse opens the patient's prescription (sorted by room, alphabetically or by category, with *check needed* first). Warnings are shown first.
2. **Prepare the pillbox** – the nurse scans each medication package, and the app compares it with the order.
3. **Compare the tablets** – for every medication, the app shows image, colour, shape, imprint and number of tablets. Hospital pharmacies also use comparison images (Schlosser, 2018). The prototype uses simple drawings; for a real product, photos could be licensed, for example from ABDATA Plus X (ABDATA, 2026).
4. **Pillbox barcode** – each pillbox gets a barcode for one patient, one day and one time slot.
5. **Scan at the bedside** – the nurse scans the wristband and the pillbox. The app checks the five rights: patient, medication, dose, route and time.
6. **Document** – one tap confirms the administration. Delegated tasks are recorded with the supervising nurse. The *Progress* tab shows how far the round is, who still needs medication (most urgent first) and what has been given.

## Add-ons

The hospital's subscription decides which add-ons are active. In the prototype, *More → Plan and add-ons* only shows the current plan, the active add-ons and the ones that are not active. *Change plan* at the top right of that page opens the plans: Basic (no add-ons), Flex (choose one by one) and Complete (all add-ons). The plan names are demo data.

- **Support level flag:** marks patients who need supervised intake.
- **Order delay alert:** reminds the team when an order is still open.
- **Roles and training levels:** records delegated tasks with the supervising nurse.
- **Perioperative medication:** reminders before and after surgery, based on the table by *Stationsapotheker:in NRW* (2025). The physician decides.
- **Practice round:** trainees practise the round with fictional patients, practice codes and short questions. Practice data stay separate from the real documentation. An *End practice* button (German: *Übung beenden*) stays visible at the top the whole time.
- **Help after an error:** protect the patient, report the event, get support. In a German survey, 60% of nurses had been a "second victim" at least once (Strametz et al., 2021).

## Technical concept

- **Mobile scanning:** barcode scanning of medication packages, pillboxes and patient wristbands.
- **Medication database:** medication information and patient medication plans.
- **Automated controls:** comparison of prepared vs. prescribed medication (may fall under the EU MDR).
- **Documentation:** secure recording of medication administration, integrated with the hospital information system (HIS).

## Target users

Nurses in small hospitals. Nursing homes and rehabilitation facilities are a possible later step.

## Business model

MediMatch is planned as software as a service: **€10 per bed and month**, optional add-ons for €3 per bed and month and a one-time fee of €7,500 for setup, interface and training. The goal is 25 hospitals in year 3, about 1.4% of the 1,807 German hospitals (Destatis, 2026). All prices and customer numbers are our own assumptions.

## Click prototype

A clickable smartphone prototype, available in **English** and **German**. Pick your language: [choose on the start page](https://koanqq.github.io/MediMatch/prototype/), or use the links below.

| | 🇬🇧 English | 🇩🇪 Deutsch |
|---|---|---|
| Try it online | [Open](https://koanqq.github.io/MediMatch/prototype/en/) | [Öffnen](https://koanqq.github.io/MediMatch/prototype/de/) |
| File | [`prototype/en/index.html`](prototype/en/index.html) | [`prototype/de/index.html`](prototype/de/index.html) |

**Run locally:** download the file for your language and open it in any browser. No installation needed.

**Updates:** the online prototype checks for a newer version each time it is opened and loads it by itself. A round in progress is never interrupted; the new version then loads when the round is ended.

The prototype shows how hospital nurses use MediMatch during a medication round (demo patients, morning round):

1. **Round overview:** patients with status (pillbox to prepare, check needed, pillbox ready, given).
2. **Prescription:** medication due now and later, with warnings that the nurse acknowledges or sends to the physician.
3. **Prepare the pillbox:** scan the package, compare the tablet with the image, then swipe to the next medication.
4. **Pillbox barcode:** label for patient, day and time slot.
5. **At the bedside:** scan wristband and pillbox, check the five rights, confirm the administration.
6. **Progress:** which patients still need their medication, and what has been given (lists *Still to give* and *Given*).
7. **Protocol:** every scan, alert and reaction with time, place and person. If a medically necessary key measure is not documented, German law presumes that it did not take place (§ 630h (3) BGB).
8. **Intake instructions:** before, with or after a meal, and how much water.
9. **Help after an error:** next steps and support for the nurse.
10. **Practice round:** can be started directly on the start screen with *Practise* (German: *Üben*).
11. **Larger text:** a display setting for easier reading, switched on or off under *More → Display* (German: *Mehr → Anzeige*).
12. **More:** *Help after an error* and *Practice round* under *Support*, *Ward statistics* and *Plan and add-ons* under *Ward*, then the display setting and *End round*, which asks for confirmation because it clears the round.

All scans are **simulated**; no camera is used. The dashed "Demo" buttons show what happens when a wrong package or a wrong pillbox is scanned.

Notifications (e.g. a prescription change) appear in the area above the phone, stay for 8 seconds, and disappear when clicked.

The earlier PillPal course-exercise prototype is kept on the [`pillpal`](https://github.com/koanqq/MediMatch/tree/pillpal) branch.

## Team

Tatiana Chrzeszczyk · Koan Chung

## Use of AI

The clickable prototype was built with the support of **Claude**, an AI assistant by Anthropic.

## Status

Course prototype for teaching purposes. Not a medical device and not for clinical use.

## References

- ABDATA Pharma-Daten-Service. (2026). *Plus X: Das Plus an Arzneimittelinformationen* [Brochure]. https://abdata.de/produkte/plus-x/
- Baehr, M. (2018). Traditionelle Arzneimittelversorgung in der Klinik. In M. Baehr & S. Melzer (Hrsg.), *Closed Loop Medication Management* (S. 3–13). Medizinisch Wissenschaftliche Verlagsgesellschaft.
- Bürgerliches Gesetzbuch (BGB), § 630h. https://www.gesetze-im-internet.de/bgb/__630h.html
- Destatis. (2026, October 28). *1,2 % mehr Krankenhausbehandlungen im Jahr 2025* [Press release no. 376]. https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/10/PD26_376_231.html
- Poon, E. G., et al. (2010). Effect of bar-code technology on the safety of medication administration. *New England Journal of Medicine, 362*(18), 1698–1707. https://doi.org/10.1056/NEJMsa0907115
- Schlosser, S. (2018). Unit-Dose-Versorgung in Deutschland. In M. Baehr & S. Melzer (Hrsg.), *Closed Loop Medication Management* (S. 72–84). Medizinisch Wissenschaftliche Verlagsgesellschaft.
- Schlosser, S., Lemmer, L., Eisend, S., Erdmann, C., Geckler, T., Hoffmann, M., Jerkel, B., Schmitz, K., Schulze, F., & Weller, F. (2025). Unit-Dose-Versorgung in deutschen Krankenhäusern – 2024 [Poster]. ADKA-Ausschuss Unit-Dose. https://www.landeskrankenhaus.de/media/Landeskrankenhaus/Landeskrankenhaus/Unternehmen/Apotheken/Poster2025-13.04.2025-mitRand.pdf
- Stationsapotheker:in NRW. (2025). Perioperatives Medikationsmanagement [Table].
- Strametz, R., et al. (2021). Prevalence of second victims, risk factors, and support strategies among German nurses (SeViD-II survey). *International Journal of Environmental Research and Public Health, 18*(20), 10594. https://doi.org/10.3390/ijerph182010594
- Tan, W., et al. (2024). The impact of barcode-assisted medication administration on medication administration errors in non-unit-dose settings: A systematic review [Preprint]. medRxiv. https://doi.org/10.1101/2024.10.06.24314967
