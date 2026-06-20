# Looker Backup

This repository contains backed-up Looker projects (LookML models and views), exported dashboard PDFs, and dashboard URL references. Each Looker project folder follows the naming convention `<project_id>_<project_id>` and contains a `models/` directory, a `views/` directory, and a `project_metadata.json`.

---

## Folder Index

### Looker Projects

| Folder | Project ID | Description |
|--------|------------|-------------|
| [DPI_with_Tickers_DPI_with_Tickers](DPI_with_Tickers_DPI_with_Tickers/) | `DPI_with_Tickers` | LookML project for DPI (Deep Packet Inspection) data combined with ticker/stock-style metrics. |
| [HedgeFund_Model_HedgeFund_Model](HedgeFund_Model_HedgeFund_Model/) | `HedgeFund_Model` | Data model for hedge fund analytics and reporting. |
| [KSA_Mike_test_KSA_Mike_test](KSA_Mike_test_KSA_Mike_test/) | `KSA_Mike_test` | Sandbox / test project for KSA (Kingdom of Saudi Arabia) market exploration. |
| [Looker-Omni_Looker-Omni](Looker-Omni_Looker-Omni/) | `Looker-Omni` | Core Omni data model used as a base or shared reference across Looker projects. |
| [Omni-Explorer_v2_Omni-Explorer_v2](Omni-Explorer_v2_Omni-Explorer_v2/) | `Omni-Explorer_v2` | Version 2 of the Omni Explorer project — extended market intelligence exploration model. |
| [daily_ftr_marketintel_profile_xl_daily_ftr_marketintel_profile_xl](daily_ftr_marketintel_profile_xl_daily_ftr_marketintel_profile_xl/) | `daily_ftr_marketintel_profile_xl` | Daily market intelligence profile model (XL granularity) for FTR (Fintech/Telco Research) consumer profiling. |
| [ftr_marketintel_profile_monthly_xl_ftr_marketintel_profile_monthly_xl](ftr_marketintel_profile_monthly_xl_ftr_marketintel_profile_monthly_xl/) | `ftr_marketintel_profile_monthly_xl` | Monthly version of the FTR market intelligence profile model at XL granularity. |
| [hex_rides_hex_rides](hex_rides_hex_rides/) | `hex_rides` | Ride-hailing analytics model using H3 hexagon spatial indexing. Backed by Bitbucket (`eurekaanalytics/looker_omni3.0`). |
| [ioh_competition_data_model_ioh_competition_data_model](ioh_competition_data_model_ioh_competition_data_model/) | `ioh_competition_data_model` | Competitive intelligence data model for IOH (Indosat Ooredoo Hutchison) market analysis. |
| [ioh_hex_rides_ioh_hex_rides](ioh_hex_rides_ioh_hex_rides/) | `ioh_hex_rides` | IOH-specific ride-hailing model with H3 hex spatial data. |
| [ioh_tm_ioh_tm](ioh_tm_ioh_tm/) | `ioh_tm` | IOH transaction/mobility model covering app usage (Grab, Gojek, Shopee, Tokopedia, etc.). |
| [ksa_mobility_new_ksa_mobility_new](ksa_mobility_new_ksa_mobility_new/) | `ksa_mobility_new` | Updated mobility analytics model for the KSA market. |
| [marketplace_extension_api_explorer_marketplace_extension_api_explorer](marketplace_extension_api_explorer_marketplace_extension_api_explorer/) | `marketplace_extension_api_explorer` | Looker Marketplace extension — API Explorer tool for browsing the Looker API. |
| [marketplace_multicloud-billing-dashboard_marketplace_multicloud-billing-dashboard](marketplace_multicloud-billing-dashboard_marketplace_multicloud-billing-dashboard/) | `marketplace_multicloud-billing-dashboard` | Looker Marketplace extension — multi-cloud billing dashboard template. |
| [monthly_regular_ftr_marketintel_competition_xl_monthly_regular_ftr_marketintel_competition_xl](monthly_regular_ftr_marketintel_competition_xl_monthly_regular_ftr_marketintel_competition_xl/) | `monthly_regular_ftr_marketintel_competition_xl` | Monthly competitive intelligence model (XL granularity) for FTR market intel. |
| [true_monthly_ftr_marketintel_competition_true_monthly_ftr_marketintel_competition](true_monthly_ftr_marketintel_competition_true_monthly_ftr_marketintel_competition/) | `true_monthly_ftr_marketintel_competition` | True-monthly (calendar-aligned) version of the FTR competitive intelligence model. |
| [xl_daily_video_streaming_ftr_marketintel_profile_xl_daily_video_streaming_ftr_marketintel_profile](xl_daily_video_streaming_ftr_marketintel_profile_xl_daily_video_streaming_ftr_marketintel_profile/) | `xl_daily_video_streaming_ftr_marketintel_profile` | Daily profile model scoped to video-streaming app usage within the FTR market intel framework. |
| [xl_q1_24_xl_q1_24](xl_q1_24_xl_q1_24/) | `xl_q1_24` | Snapshot model for Q1 2024 XL market intelligence data. |

---

### Supporting Folders

#### [Dashboard_URLs](Dashboard_URLs/)
Reference files for all Looker dashboard URLs.

| File | Description |
|------|-------------|
| `dashboard_urls.json` | Machine-readable JSON mapping dashboard names to their Looker URLs. |
| `dashboard_urls.txt` | Plain-text list of dashboard URLs. |
| `looker_dashboards.html` | HTML page listing all dashboards with clickable links. |
| `download_all_dashboards.html` | HTML utility page for bulk-downloading dashboards. |

#### [dashboard_pdfs](dashboard_pdfs/)
Exported PDF snapshots of Looker dashboards (exported June 2026). Dashboards are grouped by analysis theme:

| Series | Theme |
|--------|-------|
| **1a–1g** | Category & Brand Overview, Daily Trends (Nation, Geography, Engagement, Intensity, SES, New & Repeat Users) |
| **2a–2i** | Customer Profile Similarity (Age, Gender, Engagement, Category Intensity, Pre-Paid vs Post-Paid, User Churn) |
| **3a** | Duplication & Share of Requirements |
| **4a, 4d** | Category & Brand Customer Headroom |
| **6a** | Channel visitation by category users |
| **7a–7d** | Market Share & Reach / Physical Availability (Geography, Engagement, Intensity) |
| **8a–8f** | Mobility — Brand Routes, Supply/Demand Ratios, Performance by Category Intensity |

---

## Project Structure (per Looker project folder)

```
<project_folder>/
├── models/          # LookML model files (.model.lkml) — define Explores and joins
├── views/           # LookML view files (.view.lkml) — define dimensions and measures
├── project_metadata.json  # Looker project config (ID, git remote, PR mode)
└── README.md        # Auto-generated Looker project README
```
