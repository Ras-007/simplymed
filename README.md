# Lab-Report-Summarizer

# PlainMed — Lab Report & Prescription Plain-English Translator

**PlainMed** is a lightweight, browser-based web app that helps everyday people understand confusing medical lab reports and prescriptions in calm, plain, jargon-free language.

No terminal, local setup, or medical background required.

---

## What It Does

* **Plain-English Breakdown:** Paste text or upload a photo/PDF of a lab report or prescription to get a simple, structured explanation.
* **Item-by-Item Lab View:** Translates common markers (e.g., `HbA1c`, `TSH`, `CBC`) and highlights whether values appear normal, slightly high, or low.
* **Prescription Decoder:** Converts confusing medical shorthand (`BD`, `TDS`, `SOS`, `1-0-1`, `AC/PC`) into clear morning/afternoon/night schedules with food timing notes.
* **Instant Sample Modes:** Includes built-in sample lab report and prescription buttons so anyone can test the app immediately.
* **Doctor Visit Questions:** Suggests 3 practical, non-alarming questions to ask your doctor or pharmacist at your next appointment.
* **Print / Save Summary:** Clean, printer-friendly output so users can save or share the breakdown with family or caregivers.

---

## How to Use

1. Open the app in your browser (desktop or mobile).
2. Choose one of the options:
   * Paste text from a lab report or prescription into the input box.
   * Upload a photo or PDF of your document.
   * Click **Try a Sample** (Blood Test or Prescription) to see how it works.
3. Review the plain-English summary, breakdown, and suggested questions.
4. Click **Print / Save Summary** if you want to keep a copy.

---

## Project Structure

Built as a simple single-page web app (HTML/CSS/JS or React) generated and previewed in **Google AI Studio**, designed to run entirely in the browser with no command-line setup.

```text
plainmed/
├── index.html      # Main app interface (or generated React entry)
└── README.md       # Project documentation
