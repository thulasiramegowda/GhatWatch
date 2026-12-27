# GhatWatch
**Trust-aware satellite mapping of floods and landslide risk in the Western Ghats**

> Status: research and planning. No results yet. Kottayam (Kerala) is our pilot district.

## Why we are building this

Floods and landslides return to Kerala and coastal Karnataka in heavy monsoons. One of us is from Dakshina Kannada and has seen these problems at home. We are second-year students, and we want to keep working on this beyond one hackathon.

## The problem

- Monsoon cloud hides the ground from optical satellites when maps are needed most.
- A coloured map does not tell people where it might be wrong.
- Hills, dense vegetation and built-up areas are hard for satellite radar.

## What already exists

| Existing work | What it does well | What we want to add |
|---|---|---|
| [ISRO / NRSC flood mapping](https://www.nrsc.gov.in/Floods_Inundation_2022) | National satellite flood maps | An open pipeline with published local error |
| [Copernicus Global Flood Monitoring](https://elib.dlr.de/218412/1/1-s2.0-S0034425725005127-main.pdf) | Free automatic radar flood maps, including an exclusion mask | A locally tested and explained view of where the map cannot be trusted |
| [GSI landslide bulletins](https://keralakaumudi.com/en/en/kerala/general/parliamentary-committee-says-keralas-landslide-warning-system-has-technical-shortcomings-1790904) | Official forecasts, started in Wayanad | A susceptibility layer anyone can inspect. We do not forecast |
| [Amrita sensor-based warning](https://www.etvbharat.com/en/bharat/shifting-monsoon-patterns-increase-keralas-landslide-risk-expert-calls-for-smarter-warning-systems-enn26080305580) | Detailed ground measurements on monitored slopes | Wider, coarser screening that needs no installed hardware |
| [Research studies on the 2018 flood](https://core.ac.uk/download/228306479.pdf) | Show that radar can map the flood | A tested, repeatable service around the method |

These groups do important work. GhatWatch is meant to complement them, not replace them.

## Our approach

1. **Flood layer:** Sentinel-1 radar, which sees through cloud. U-Net baseline compared with the TerraMind foundation model.
2. **Clear-sky branch:** Prithvi-EO-2.0 on Sentinel-2 optical images.
3. **Landslide susceptibility:** terrain, rainfall, vegetation and soil data with a Random Forest model.
4. **Delivery:** a FastAPI service in Docker that serves GeoJSON layers to a simple map.

## What makes our approach different

- **Three answers, not two:** flooded, not flooded, or cannot tell.
- **Local testing:** benchmark scores and Kottayam scores reported separately, failures included.
- **Traceable outputs:** observation date, model version and digital signature on every layer.
- **Open and low-cost:** open-source code and models, free satellite data and free GPUs.

## Pilot and evaluation

- District: Kottayam. It has both lowland flooding and hill slopes.
- Flood event: August 2018.
- Flood metrics: water IoU, F1, precision, recall.
- Landslide metrics: ROC-AUC and PR-AUC on areas held out from training.

## Roadmap

- [ ] Download data for Kottayam
- [ ] Simple threshold flood map
- [ ] U-Net and TerraMind models
- [ ] Landslide susceptibility layer
- [ ] Secure API and map viewer
- [ ] Talk to local users
- [ ] Test in Dakshina Kannada

## Limitations

- This is not an early warning system. Satellites pass only every few days.
- Susceptibility shows where slopes are prone, not when they will fail.
- Results will need local validation before anyone relies on them.

## Team

Thulasi and Sudeeksha, second-year students at REVA University.
