# IPCC Input Data Metadata JSON Generator

[IPCC Input Data Metadata JSON Generator](https://maihong-data.github.io/metadata_json_generator/metadata_json_generator.html)

A single-file, browser-based tool for authoring metadata for one figure/table and exporting it as a JSON record. All processing happens locally in the browser; no data is uploaded anywhere.

## File

- `metadata_json_generator.html` — the complete application (HTML, CSS, JavaScript in one file).

## Quick start

1. Open `metadata_json_generator.html` in any modern browser (Chrome, Edge, Firefox, Safari). No install, build step, or server is required.
2. Fill in the metadata fields for the figure/table.
3. Use **Preview JSON** to inspect the output and see validation results.
4. Use **Download JSON** to save the record. Downloading is blocked until all issues are resolved.

## Workflow

### 1. Element identification

- **Report** (required): `Main report`, `SPM`, or `TS`.
- **Chapter** (required when `Report` is `Main report`): Chapters or `Interactive Atlas (AI)`.
- **Element location** (shown only for a main-report chapter): `Main Chapter`, `Box`, `Cross-Chapter Box`, `Cross-WG Box`, `Appendix (A)`, `Supplementary Material (SM)`, or `Frequently Asked Questions (FAQ)`.
- **Element number** (optional; hidden for `Main Chapter`): the Box/FAQ number within the chapter.
- **Element type** (required): `Figure` or `Table`.
- **Figure/Table number** (required): a whole number of 1 or greater.

A read-only **Full element label** is derived automatically, for example:

| Selection | Label |
| --- | --- |
| SPM, Figure, 1 | `Figure SPM.1` |
| TS, Table, 2 | `Table TS.2` |
| Main report, Interactive Atlas, Figure, 3 | `Figure AI.3` |
| Main report, Chapter 4, Main Chapter, Figure, 1 | `Figure 4.1` |
| Main report, Chapter 4, Appendix (A), Figure, 1 | `Figure 4.A.1` |
| Main report, Chapter 4, SM, Figure, 1 | `Figure 4.SM.1` |
| Main report, Chapter 4, Box, Figure, 1 (number 2) | `Box 4.2, Figure 1` |

### 2. Data representation

- **Data Representation** (required): `data-based` or `non-data-based`.
- If `non-data-based` is selected, no further metadata is required for the record; the data source, documentation, and notes sections are hidden.
- If `data-based` is selected, provide at least one input data source, plus optional documentation sources and notes.

### 3. Input data sources

Add one entry per input dataset used in the figure/table. Each entry has a **Data Source Category**:

- `CMIP7`
- `CMIP6/CMIP6Plus`
- `CODEX-CMIP6`
- `Other`

The form fields shown depend on the category.

**CMIP categories (`CMIP7`, `CMIP6/CMIP6Plus`, `CODEX-CMIP6`)**

- **CMIP Data ID** (required): the full DRS path. The expected number of dot-separated tokens depends on the category.
- **CMIP Dataset PID** (required): the Persistent Identifier of the dataset record in ESGF/datastore.

Example placeholders are shown automatically for the selected category:

| Category | CMIP Data ID tokens | Example Data ID | Example PID |
| --- | --- | --- | --- |
| CMIP7 | 13 | `MIP-DRS7.CMIP7.ScenarioMIP.UKNCSP.UKESM1-3-LL.scen7-vl.r4i1p1f1.glb.mon.zos.tavg-u-hxy-sea.g126.v20261030` | `hdl:21.14107/2205fd5e-17e3-38cf-b74a-bf1b9c4d2c20` |
| CMIP6/CMIP6Plus | 10 (excluding `\|Data Node`) | `CMIP6.CMIP.EC-Earth-Consortium.EC-Earth3.historical.r120i1p1f1.Amon.rsdt.gr.v20200412\|eagle.alcf.anl.gov` | `[hdl:21.14100/a31d6f22-4066-3e30-913f-501509086357]` |
| CODEX-CMIP6 | 12 | `CORDEX-CMIP6.DD.NAM-12.OURANOS.NorESM2-MM.ssp370.r1i1p1f1.CRCM5-SN.v1-r1.mon.zmla.v20260217` | `hdl:21.14103/b9146f45-a355-348e-93c7-59140715dc78` |

For CMIP6/CMIP6Plus the `|Data Node` suffix is ignored when counting tokens.

**Other (non-PID data)**

- **Input Data Name** (required)
- **DOI** (required; must match `https://doi.org/...`)
- **Variable** (required)
- **Version** (required)
- **License type** (optional; choose from the list or select "Other" to type a value)
- **Geographical coverage** (required): north/south latitude (−90 to 90) and east/west longitude (−180 to 180). South latitude cannot exceed north latitude.

### 4. Documentation and notes

- **Relevant online documentation sources** (optional): one full literature citation per row. Add or remove rows as needed.
- **Notes** (optional): free text for computation details, version information, etc.

## Output

`Download JSON` produces a single JSON object. Records are saved as:

```
ipcc_<element-label>_<YYYY-MM-DD>.json
```

Example output for a data-based record:

```json
{
  "report": "Main report",
  "chapter": "Chapter 4",
  "element_type": "Figure",
  "element_number": 1,
  "chapter_section": "Chapter 4",
  "chapter_number": "4",
  "element_location": "Main Chapter",
  "element_context_number": null,
  "element_label": "Figure 4.1",
  "data_representation": "data-based",
  "input_data_sources": [
    {
      "data_source_category": "CMIP7",
      "cmip_data_reference_syntax": "MIP-DRS7.CMIP7.ScenarioMIP.UKNCSP.UKESM1-3-LL.scen7-vl.r4i1p1f1.glb.mon.zos.tavg-u-hxy-sea.g126.v20261030",
      "dataset_store_tracking_id_pid": "hdl:21.14107/2205fd5e-17e3-38cf-b74a-bf1b9c4d2c20"
    },
    {
      "data_source_category": "Other",
      "input_data_name": "Historical CO2 emissions",
      "doi": "https://doi.org/10.5194/essd-17-965-2025",
      "variable": "co2",
      "version": "2025",
      "license_type": "CC BY 4.0",
      "geographical_coverage": {
        "north_latitude": 90,
        "south_latitude": -90,
        "east_longitude": 180,
        "west_longitude": -180
      }
    }
  ],
  "relevant_online_documentation_sources": [
    "Friedlingstein, P. et al. (2025). Global Carbon Budget 2025. Earth System Science Data, 17, 965-1039. https://doi.org/10.5194/essd-17-965-2025"
  ],
  "notes": null
}
```

## Validation

Click **Preview JSON** or **Download JSON** to validate. Errors are listed per record and per data source, and downloading is blocked while any issue remains. Rules include:

- `Report` required; `Chapter` required for the main report.
- `Element type` and `Figure/Table number` required (whole number ≥ 1).
- `Data Representation` required.
- Data-based records require at least one input data source.
- CMIP sources require a CMIP Data ID (correct token count for the category) and a CMIP Dataset PID.
- Other sources require Input Data Name, a valid DOI URL, Variable, Version, and all four geographical bounds.

## Privacy and offline use

Everything runs in the browser. No network requests are made and no data leaves the machine, so the file can be used fully offline.

## Browser support

Works in current versions of Chrome, Edge, Firefox, and Safari. No dependencies or build tooling required.
