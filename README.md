# DT-Coating-Control-Centre
open-source Protective Coating Planning, Calculation &amp; Quality Assurance Tool.
# DT Coating Control Centre

**A browser-based protective coating planning, calculation and quality-assurance tool by Dynamic Technologies (Pvt) Ltd.**

The DT Coating Control Centre brings several everyday coating-work calculations and records into one application. It is intended to help coating contractors, applicators, inspectors, workshop teams and project managers plan coating work, check application conditions, estimate paint quantities and review wet-film and dry-film thickness readings.

The application runs in a modern web browser. The supplied project is a static website: it does not require a database, PHP, Node.js, or a server-side application.

> **Important:** This is a planning and quality-control aid. It is not a substitute for the coating manufacturer's product data sheets, the project specification, competent inspection, calibrated instruments or the applicable standards. The user must verify all project limits, coating schedules and acceptance criteria before using results for a real job. Preset systems and example values are illustrative, not certified coating specifications.

---

## What can I use it for?

### 1. Climate and dew-point checks

Before painting, the application helps the user review the relationship between:

- Air temperature
- Relative humidity
- Steel surface temperature
- Calculated dew-point temperature
- Difference between steel temperature and dew point

It provides a condition assessment, charts and a condition matrix. It also includes a simulated 24-hour climate view and lets the user log climate readings.

The application uses the Magnus dew-point approximation. Its built-in warning values are general guidance; the coating manufacturer's data sheet and project specification take priority.

### 2. Surface preparation and rust assessment

The surface section helps users record or explore:

- Rust grades A, B, C and D, based on the ISO 8501-1 terminology
- Blast-cleaning grades Sa 1, Sa 2, Sa 2½ and Sa 3
- Steel grit sizes and indicative surface-profile values
- An illustrative surface-profile cross-section
- Editable allowances for additional primer associated with pitting and surface profile

The profile illustrations and extra-primer allowances are estimates. Actual surface profile must be measured using a suitable method and the project requirements.

### 3. Coating system designer

The coating designer supports a system of two to five coats. Users can:

- Select a coat count and starting coat arrangements
- Enter coat names and colours
- Set target dry-film thickness (DFT) for each coat
- Enter volume-solids percentages
- Calculate wet-film thickness (WFT)
- Estimate theoretical paint quantities and quantities including losses
- Balance coat thicknesses against a target total DFT
- Add coating brands, including custom brand names saved in the browser
- Use example starting templates for C3, C4, C5 and an IMO PSPC ballast-tank system
- Select an application method (airless spray, conventional spray, roller or brush)
- Adjust structure complexity and work rate
- Enter pack size and price per litre
- Mark stripe coats
- Enter minimum and maximum recoat intervals
- View an indicative coat-application and waiting-time timeline
- Estimate paint packs to order, application hours, elapsed time and paint cost when prices are entered

**Template caution:** The C3/C4/C5 and PSPC templates are starting points only. They do not establish that a particular product or system complies with a project, ISO 12944, IMO PSPC or any other specification. Confirm the exact products, preparation, DFT, stripe-coating requirements, recoat windows and application conditions against the approved specification and current product data sheets.

### 4. Wet-film thickness (WFT) to dry-film thickness (DFT)

The WFT section supports calculations from wet-film readings using the entered volume-solids and thinner values. Users can:

- Enter WFT readings for each coat
- Calculate average WFT
- Calculate the corresponding DFT
- Compare calculated values with nominal targets
- Work with the coats defined in the system designer

The calculation shown in the application is:

`DFT = WFT × volume solids % ÷ (100 + thinner %)`

Use the coating manufacturer's stated measurement and thinner-correction method where it differs.

### 5. Bulk DFT reading analysis

The DFT analysis section is designed for a group of thickness readings rather than a single reading. It supports:

- Typing or pasting readings
- Loading the included sample CSV
- Uploading a CSV exported by a compatible digital coating-thickness gauge
- Recognising a DFT/thickness/reading/value/measurement column
- Reading common comma-, semicolon- or tab-separated files
- Converting readings identified as mils into micrometres
- Assigning or retaining measurement point references where available
- Calculating basic statistics and displaying a reading distribution histogram
- Reviewing the nominal DFT and built-in 80:20 or 90:10 acceptance-rule options
- Displaying an indicative process-capability (Cpk) result and identifying readings beyond three standard deviations

**Gauge compatibility:** The application reads CSV files. It does not currently connect directly to a Bluetooth gauge, pair with a phone or computer, or receive live readings. A gauge must first export its measurements to a supported CSV file. Different gauge manufacturers use different CSV layouts, so check the imported values and point references before relying on the analysis.

**Acceptance caution:** The built-in rules and statistical calculations are aids for reviewing data. They must not be treated as universal acceptance criteria. Confirm the applicable inspection standard, specification, sampling plan, lower and upper limits, rounding rules and statistical method for each project. Cpk is meaningful only when its assumptions and specification limits are appropriate.

### 6. QA guide

The page includes a section for opening a separate coating QA guide HTML document. The uploaded ZIP does **not** contain that guide file. If you have the guide, place it beside `index.html` and name it:

`DT_Tanker_Coating_QA_Digital_DFT_Guide.html`

Alternatively, use the page's guide-file picker to open a local HTML guide.

### 7. Reports and job records

The application includes fields for company, reporter, client and project/asset details. It can:

- Export job information and analysis to Excel
- Export a report to Word
- Save a job record in the browser
- Log climate readings
- Keep saved records in the current browser profile on the current device

**Data storage:** Job records, climate logs and custom coating-brand entries use browser local storage. They are not automatically uploaded to a DT server, synchronised between devices or backed up online. Clearing browser data, changing browser profiles or using another device may make locally saved records unavailable. Export important reports and keep a separate backup.

---

## Who is this application for?

| Audience | How it may help |
|---|---|
| Protective-coating contractors | Estimate coating quantities, plan coat schedules and review site conditions. |
| Blasting and painting companies | Consider surface preparation, profile and coating-system requirements in one workflow. |
| Paint applicators and supervisors | Check climate conditions, WFT and DFT calculations during application. |
| QA/QC inspectors | Organise readings, review thickness distributions and prepare records for inspection. |
| Tank, tanker and fabrication workshops | Support coating planning for tanks, trailers, steel fabrications and industrial equipment. |
| Industrial asset owners and maintenance teams | Review coating proposals and organise project coating records. |
| Marine, infrastructure and industrial project teams | Use the calculations as supporting tools alongside approved project specifications. |
| Coating manufacturers and technical representatives | Demonstrate coating-system calculations and explain application parameters. |
| Students and trainers | Learn the relationships between dew point, surface preparation, WFT, DFT and paint quantities. |
| Software developers and engineering teams | Extend the tool, add gauge integrations, improve reports or connect it to a project-management system. |

The application is not limited to tanker painting. Its subject is protective coating work on steel and industrial assets generally. Its suitability for a particular industry or project depends on the project specification and validation of the calculations.

---

## Installation — for a normal computer user

You do not need to know programming to try the application.

### Option A: Download and open

1. Open this GitHub repository.
2. Select **Code → Download ZIP**.
3. Extract the ZIP file to a folder on your computer.
4. Open the extracted folder.
5. Double-click `index.html`.
6. The application should open in your default web browser.

Some browsers restrict certain local-file features. If a feature does not work when opened directly, use Option B.

### Option B: Run it using a small local web server

This is recommended for more reliable testing.

**Windows**

1. Install Python 3 if it is not already installed.
2. Extract the project ZIP.
3. Open the extracted project folder in File Explorer.
4. Click the address bar, type `cmd`, and press Enter.
5. In the Command Prompt window, run:

   ```bash
   py -m http.server 8000
   ```

6. Open this address in your browser:

   `http://localhost:8000`

7. To stop the local server, return to Command Prompt and press `Ctrl + C`.

**macOS or Linux**

Open a terminal in the extracted project folder and run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

The server is only for local testing. It does not turn the application into a multi-user online system.

---

## Publish it on GitHub

1. Sign in to GitHub or create an account.
2. Select **New repository**.
3. Give the repository a name, for example `dt-coating-control-centre`.
4. Add a short description, such as:

   `A browser-based protective coating planning, paint calculation and DFT quality-control tool.`
5. Choose Public or Private according to your publishing intention.
6. Create the repository.
7. Upload the project files and folders, keeping their folder structure:

   ```text
   dt-coating-control-centre/
   ├── index.html
   ├── README.md
   ├── image/
   │   └── logo.png
   ├── lib/
   │   ├── bootstrap.bundle.min.js
   │   ├── chart.umd.js
   │   ├── docx.umd.js
   │   └── xlsx.full.min.js
   └── sample-dft-gauge.csv
   ```

8. Commit the files.

The README will appear on the repository front page and explain the project to visitors.

### Optional: Publish a live demonstration with GitHub Pages

GitHub Pages can host this static application:

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Under the build/deployment section, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save and wait for GitHub Pages to publish the site.
6. Open the Pages URL shown by GitHub.

Keep `index.html`, `image/` and `lib/` in their expected locations. The optional QA guide will also need to be added if you want that section to open the guide by its default filename.

GitHub Pages is static hosting. It does not provide shared user accounts, a central job database, private project storage or automatic synchronisation.

---

## Technology used

The supplied project contains:

- HTML5 for the application structure
- CSS for layout and presentation
- JavaScript for calculations, interaction and browser-side storage
- Bootstrap 5.3.3 for responsive interface components
- Chart.js for charts and the DFT histogram
- SheetJS (`xlsx`) for Excel export
- docx.js for Word document generation
- Browser `localStorage` for local records and custom brand entries

The JavaScript libraries are included in the `lib/` folder. The page also references Google Fonts online, so the selected fonts may require an internet connection. The application itself does not include a server-side API or database.

---

## Important technical and operational limitations

- **No user login or roles:** Anyone with access to the browser page can use the application on that device.
- **No central database:** Saved jobs and climate logs are local to the browser.
- **No direct Bluetooth connection:** DFT readings are imported through CSV, not streamed directly from a gauge.
- **CSV format differences:** Gauge exports vary. Validate imported readings, units, columns and reference points.
- **No automatic standards certification:** A standards name in a label or template does not certify a coating system or inspection result.
- **Illustrative assumptions:** Some surface-profile, pitting, loss, work-rate and recoat-time values are estimates or editable assumptions.
- **No cloud backup:** Export and back up important records yourself.
- **Project verification required:** Confirm calculations, acceptance rules, templates and report contents with qualified coating personnel before operational use.

---

## Development roadmap

Potential future improvements include:

1. Direct Bluetooth Low Energy (BLE) integration for supported DFT gauges.
2. A gauge compatibility layer for different manufacturers and CSV formats.
3. Live DFT collection with measurement point, location, coat and timestamp.
4. Project-based cloud storage, user accounts and permissions.
5. Multi-user access for site inspectors, workshop supervisors and project managers.
6. Synchronisation between mobile devices, laptops and a central project database.
7. Inspection maps and tank/structure measurement-point layouts.
8. Configurable standards, acceptance rules and sampling plans, with clear references and version control.
9. More detailed coating material cost, labour and project progress reports.
10. QR-code project identification and digital inspection sign-off.
11. API integration with workshop, ERP, quotation and project-management systems.
12. A mobile-friendly field-inspection workflow and offline synchronisation.

These are proposed development opportunities, not features currently included in the supplied application.

---

## Project origin

**Dynamic Technologies (Pvt) Ltd — Sri Lanka**

The DT Coating Control Centre is intended to support protective coating planning and quality assurance for industrial steelwork, tanks, road tankers, trailers, machinery and fabricated structures.

Website: https://www.dynamictecsl.com/

---

## Contributing

Suggestions, bug reports and code contributions are welcome.

When reporting a calculation issue, include:

- The application section
- The input values used
- The result displayed
- The expected result and the calculation method or specification used for comparison

Do not include confidential customer information, private project documents or sensitive inspection records in public issue reports.

---

## Licence

No open-source licence is included in the supplied project. Before publishing the repository as open source, the project owner should select and add a licence file (for example, MIT or Apache-2.0) and confirm the redistribution terms for all bundled third-party libraries, fonts, logos and other assets.

Until a licence is added, GitHub users can view the repository, but they do not automatically receive permission to reuse, modify or redistribute its contents.
