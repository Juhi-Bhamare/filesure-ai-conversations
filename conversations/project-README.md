# FileSure Company Intelligence Dashboard

A React + TypeScript dashboard built as a take-home project to explore
and review company filing records for **Tarangini Packaging Private
Limited**.

> **Dataset notice:** The supplied filing dataset identifies the company
> and its figures as fictional/demo data. The dashboard should not be
> presented as verified real-world company information.

## Project overview

The application organizes company filing information into four views:

-   **Overview** --- headline financial metrics, filing and director
    counts, financial performance summary, data-quality observations,
    and financial history.
-   **Financials** --- revenue and profit analysis, profit margin,
    reported financial-year coverage, and notable revenue movements.
-   **Timeline** --- chronological view of the available filing records.
-   **Filings** --- searchable and filterable filing register with
    filing IDs, filing types, dates, financial years, and status.

## Technology

-   React
-   TypeScript
-   Vite
-   Tailwind CSS v4
-   Recharts
-   Lucide React

## Getting started

### Requirements

-   Node.js and npm

### Install dependencies

``` bash
npm install
```

### Run the development server

``` bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173/`.

To make the development server accessible to other devices on the same
network:

``` bash
npm run dev -- --host 0.0.0.0
```

### Create a production build

``` bash
npm run build
```

### Preview the production build

``` bash
npm run preview
```

Open the preview URL printed by Vite, usually `http://localhost:4173/`.

## Data handling and validation notes

The supplied dataset was reviewed during development. Important points
retained in the dashboard include:

-   There are **19 filing records**.
-   There are **10 Accounts filings**.
-   Filing ID **S1081** appears twice. Both records are retained and
    surfaced as a duplicate-record observation.
-   The FY **2020--21** financial data is absent. The dashboard
    represents the missing year as a gap rather than treating it as
    zero.
-   For FY **2021--22**, the revised accounts filing is used for the
    financial summary while the original filing remains in the filing
    history.
-   A loan repayment dated **30 June 2019** predates the matching loan
    registration dated **20 January 2020**. This chronology anomaly is
    surfaced rather than silently corrected.
-   Revenue and profit figures are normalized and displayed in INR
    crore, with smaller values formatted in lakhs.
-   Large percentage movements are calculated from the reported values.
    Movements from a very small prior-year base are flagged for review
    rather than hidden.

These observations describe the supplied demo dataset. They are not
independent verification of official company records.

## Verification performed

The project was checked during development for:

1.  Data loading and navigation across all four pages.
2.  Filing search, including duplicate ID `S1081` and revised filing
    `S1171`.
3.  Filing category filtering, including the Accounts filter.
4.  Chronological ordering of timeline records.
5.  Financial summary values and chart tooltips.
6.  Mobile navigation.
7.  Empty search results and clearing the search.
8.  Successful production compilation and bundling.

The production build completed successfully:

``` text
✓ 2845 modules transformed.
✓ built
```

## Known build warning

The production build reports that the generated JavaScript bundle is
larger than Vite's 500 kB warning threshold:

-   JavaScript bundle: approximately **698.43 kB**
-   Gzipped JavaScript: approximately **202.86 kB**

This is a non-blocking performance warning. The build succeeds. Code
splitting can be considered as a future optimization; the warning was
not suppressed by changing the size threshold.

## Current status

The dashboard's four pages, core data presentation, search/filter
interactions, and responsive navigation were implemented and tested. The
production build succeeds.

Before submitting, keep the original supplied dataset with the project
in the location expected by the application, and confirm that all
required project files are included in the submission.
