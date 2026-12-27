# GhatWatch

**Trust-aware satellite mapping of floods and landslide risk in the Western Ghats**

![GhatWatch project image](GhatWatch.png)

> Status: research and planning. No results yet. Our pilot district is Kottayam, Kerala.

📄 [Full project documentation](DOCUMENTATION.md)

## Why we are building this

Floods and landslides return to Kerala and coastal Karnataka in heavy monsoons. One of us is from Dakshina Kannada and has seen these problems at home. We want to keep working on this beyond one hackathon.

## The problem

- Monsoon cloud hides the ground from optical satellites when maps are needed most.
- A coloured map does not tell people where it might be wrong.
- Hills, dense vegetation and built-up areas are hard for satellite radar.

## What already exists

| Existing work | What it does well | What we want to add |
|---|---|---|
| ISRO / NRSC flood maps | National satellite flood mapping | An open pipeline with published local error |
| Copernicus Global Flood Monitoring | Free automatic radar flood maps with an exclusion mask | A locally tested and explained "cannot tell" view |
| GSI landslide bulletins | Official landslide forecasts | A susceptibility layer anyone can inspect |
| Amrita sensor-based warning | Detailed ground measurements | Wider, coarser screening without installed hardware |
| Research studies on Kerala | Show that the methods work | A tested, repeatable service |

We aim to complement this work, not replace it.

## Our approach

1. **Flood mapping:** Sentinel-1 radar, which sees through cloud. A U-Net baseline compared with TerraMind.
2. **Clear-sky check:** Prithvi-EO-2.0 on Sentinel-2 optical images.
3. **Landslide susceptibility:** Random Forest on terrain, rainfall, vegetation and soil data.
4. **Delivery:** a secured API and a simple map.

## What makes it different

- **Three answers:** flooded, not flooded or cannot tell.
- **Local testing:** Kottayam results reported separately, failures included.
- **Traceable outputs:** observation date, model version and digital signature.
- **Open and low-cost:** open-source code and models, free data and free GPUs.

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python, JavaScript |
| Model training | PyTorch, TerraTorch, segmentation-models-pytorch, scikit-learn |
| Models | TerraMind, Prithvi-EO-2.0, U-Net, Random Forest |
| Geospatial | Google Earth Engine (noncommercial), rasterio, GeoPandas, QGIS |
| Backend | FastAPI, Docker, GeoJSON |
| Viewer | Leaflet.js |
| Security | API keys, rate limiting, upload validation, signed model files, audit logs |
| Platforms | Kaggle, Hugging Face, GitHub |

## How we will measure accuracy

- **Floods:** water IoU, F1, precision and recall.
- **Landslides:** ROC-AUC and PR-AUC on areas held out from training.
- **Baseline:** every flood model must beat simple thresholding.

## Roadmap

- [ ] Collect data for Kottayam
- [ ] Build the baseline flood map
- [ ] Train U-Net and TerraMind
- [ ] Build the landslide layer
- [ ] Build the secured API and map
- [ ] Talk to local users
- [ ] Test in Dakshina Kannada

## Limitations

- This is not an early warning system. Satellites pass only every few days.
- Susceptibility shows where slopes are prone, not when they will fail.
- Results need local validation before anyone relies on them.

## Team

**Thulasi** and **Sudeeksha**, REVA University.
