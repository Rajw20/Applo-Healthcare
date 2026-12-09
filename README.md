# Apollo Hospitals – Patient Analytics Dashboard

A Power BI portfolio project exploring hospital and patient data through an interactive dashboard. The report brings together patient demographics, billing, length of stay, admission trends, diagnoses, medication and hospital-level comparisons.

![Apollo Hospitals Patient Analytics Dashboard](assets/dashboard-preview.webp)

## Project snapshot

| Dashboard indicator | Value shown in preview |
|---|---:|
| Sum of Bill Amount | 77.23M |
| Average of Stay Days | 8.15 |
| Average of Bill Amount | 77.23K |
| Patient records shown | 1K |

*These figures are reproduced from the supplied dashboard screenshot and may change when report filters or source data change.*

## Dashboard features

- **Demographics:** patient count by gender.
- **Billing analysis:** monthly bill amount split by admission type.
- **Length of stay:** average stay days KPI.
- **Hospital comparison:** patient counts and diagnosis counts by hospital.
- **Patient details:** table with hospital, bed ID, patient ID, gender, medication and stay days.
- **Admission overview:** admission-date count visual.

## Tools and concepts

- Microsoft Power BI (`.pbix`)
- Data visualization and dashboard design
- KPI reporting and healthcare analytics

## Repository structure

```text
apollo-hospital-analytics/
├── index.html
├── PROJECT2.0.pbix
├── README.md
└── assets/
    ├── apollo-logo.png
    └── dashboard-preview.webp
```

## View the project

1. Open `index.html` in a browser, or enable **GitHub Pages** to publish it as a live portfolio page.
2. To interact with the report, download `PROJECT2.0.pbix` and open it in [Microsoft Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `apollo-hospital-analytics`.
2. Upload all files and folders in this project (keep the `assets` folder and its contents).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings.

## Notes

- The dashboard preview is an image; the interactive report is the included `.pbix` file.
- The Apollo Hospitals logo is included as an asset extracted from the supplied Power BI report.
- Confirm that you have permission to publish the report, logo and any underlying data publicly before making the repository public. Remove or anonymize any patient-identifiable or confidential information first.
