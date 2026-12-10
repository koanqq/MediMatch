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

A clickable smartphone prototype (English UI; the German version is on the [`german`](https://github.com/koanqq/MediMatch/tree/german) branch) is in [`prototype/index.html`](prototype/index.html).

- **Try it online:** https://koanqq.github.io/MediMatch/prototype/
- **Run locally:** download `prototype/index.html` and open it in any browser. No installation needed.

The prototype was built during the course's "From Idea to Click Prototype" session (PillPal exercise) and shows medication reminders, a medication plan, intake history, and a carer view with missed-dose alerts. The demo bar at the top simulates push notifications.

## Team

Tatiana Chrzeszczyk · Koan Chung · Daniel El-Khachen · Kathrin Mikosch

## Status

Course prototype for teaching purposes. Not a medical device and not for clinical use.
