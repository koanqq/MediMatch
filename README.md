# MediMatch – Medication Safety App

MediMatch helps nursing staff prepare and administer medication safely in **hospitals, nursing homes / long-term care facilities, and prevention & rehabilitation centers**.

Final project for the course **Digital Health Engineering and Entrepreneurial Innovation** (Winter semester 2026/27).

## The problem

- About **1 in 20** patients experiences preventable medication-related harm, and more than **25%** of these cases are severe or life-threatening (WHO, 2023; Guntschnig et al., 2025).
- **65.5%** of errors happen at the **administration** stage, the last safety barrier before the patient (Sagua et al., 2024).
- Barcode scanning significantly reduces medication errors (Ciapponi et al., 2021).

## How MediMatch works

1. **Select patient** – the nurse opens the patient's medication profile (sorted by room or alphabetically).
2. **3D blister pack** – MediMatch shows a 3D model of how the patient's blister pack should look, with medication names and dosages.
3. **Automatic checks** – the app flags irregularities, warnings and hints (e.g. a dose reduced too fast, or a missing evening dose).
4. **Pack and verify** – the nurse packs the blister exactly as shown on screen.
5. **Document** – the administration is recorded and the next patient's pack is shown.

## Technical concept

- **Mobile scanning:** barcode scanning to identify medication packages (for the 3D model and inventory).
- **Medication database:** medication information and patient medication plans.
- **Automated controls:** comparison of prepared vs. prescribed medication (may fall under the EU MDR).
- **Documentation:** secure recording of medication administration, integrated with the hospital information system (HIS).

## Target users

Nursing staff caring for patients such as older adults with polypharmacy, first-time hospital patients, and people with early-stage dementia.

## Market

Target facilities in the EU, UK, US, Canada and Australia. Estimated potential annual revenue of about **€517 million** (eMAR benchmark price × bed count).

## Click prototype

A clickable smartphone prototype, available in **English** and **German**. Pick your language: [choose on the start page](https://koanqq.github.io/MediMatch/prototype/), or use the links below.

| | 🇬🇧 English | 🇩🇪 Deutsch |
|---|---|---|
| Try it online | [Open](https://koanqq.github.io/MediMatch/prototype/en/) | [Öffnen](https://koanqq.github.io/MediMatch/prototype/de/) |
| File | [`prototype/en/index.html`](prototype/en/index.html) | [`prototype/de/index.html`](prototype/de/index.html) |

**Run locally:** download the file for your language and open it in any browser. No installation needed.

The prototype shows the MediMatch nurse workflow on one ward shift with demo patients:

1. **Patient list** sorted by room or alphabetically, with status (to prepare, check needed, done).
2. **Patient profile** with the medication plan and automatic checks (e.g. a dose reduced too fast, a missing evening dose). The nurse acknowledges the warning or asks the physician.
3. **3D blister pack** showing exactly how today's pack (morning, noon, evening, night) should look.
4. **Barcode scanning** of each package against the prescription, including a wrong-strength example.
5. **Packing** each compartment as shown, then **documentation** of the administration and a jump to the next patient.

Notifications (e.g. a prescription change) appear in the area above the phone, stay for 8 seconds, and disappear when clicked.

The earlier PillPal course-exercise prototype is kept on the [`pillpal`](https://github.com/koanqq/MediMatch/tree/pillpal) branch.

## Team

Tatiana Chrzeszczyk · Koan Chung · Daniel El-Khachen · Kathrin Mikosch

## Status

Course prototype for teaching purposes. Not a medical device and not for clinical use.
