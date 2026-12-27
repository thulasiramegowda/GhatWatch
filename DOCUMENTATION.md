# GhatWatch: Project Documentation

**Trust-aware satellite mapping of floods and landslide risk in the Western Ghats**

Status: research and planning. No models have been trained yet and there are no results to report.

## 1. Objective

To build models that map flood water and rank landslide-prone slopes from free satellite data, and to state honestly how far each answer can be trusted. Our main effort goes into data, model training and testing. The map viewer stays simple.

## 2. Problem

- Heavy monsoons bring floods and landslides to Kerala and coastal Karnataka.
- Cloud blocks optical satellites during the events themselves.
- Models that score well on public benchmarks can do much worse on new places. A NASA study reports mean IoU falling to about 0.46 to 0.49 on unseen flood events [6].
- A map without a confidence or "cannot tell" area can mislead.

One of us is from Dakshina Kannada and has seen these problems at home.

## 3. Existing approaches

ISRO's NRSC publishes satellite flood maps [1]. Copernicus produces automatic Sentinel-1 flood maps with an exclusion mask [2]. The Geological Survey of India issues landslide forecasts in Wayanad [3]. Amrita University runs sensor-based landslide warning [4]. Researchers have already mapped the 2018 Kerala flood with radar [9] and built landslide susceptibility models for Kerala [11].

So flood mapping and susceptibility modelling are not new. Our aim is to complement this work with an open, locally tested and traceable pipeline.

## 4. Proposed system

| Part | Input | Model or method | Output |
|---|---|---|---|
| Flood (radar) | Sentinel-1 VV and VH | U-Net baseline, TerraMind | Water extent |
| Flood (clear sky) | Sentinel-2, six bands | Prithvi-EO-2.0 | Water extent |
| Landslide susceptibility | Terrain, rainfall, vegetation, soil | Random Forest | Ranked slopes |
| Trust layer | Terrain, land cover, model output | Masks and thresholds | Flooded, not flooded, cannot tell |
| Service | Model outputs | FastAPI in Docker | GeoJSON map layers |

## 5. Data

| Data | Use |
|---|---|
| Sen1Floods11 [8] | Flood training, validation and testing |
| Sentinel-1 and Sentinel-2 | Kottayam flood imagery |
| Copernicus DEM | Height and slope |
| CHIRPS | Rainfall |
| SoilGrids | Soil properties |
| JRC Global Surface Water | Removing permanent water |
| 2018 Kerala landslide inventory [10] | Landslide training and testing |

## 6. Model training plan

1. **Baseline first.** Build a simple threshold (Otsu) flood map. Every model must beat it.
2. **U-Net.** Train on Sentinel-1 chips from Sen1Floods11.
3. **TerraMind.** Fine-tune the small version on the same split and compare.
4. **Prithvi-EO-2.0.** Evaluate the released flood checkpoint on optical images [5]. Fine-tune it later if time allows.
5. **Random Forest.** Train on landslide points outside the test area.
6. **Local test.** Hand-label a small set of Kottayam image chips for August 2018. These are never used for training.

## 7. How we will work towards accurate answers

- Keep training, validation and test data separate.
- Split landslide data by area, not by random pixels, so the model is not tested on neighbours of its training points.
- Do not use images taken after a landslide to predict susceptibility.
- Choose the decision threshold on validation data only.
- Report water IoU, F1, precision and recall for floods, and ROC-AUC and PR-AUC for landslides.
- Show results separately for paddy, built-up land, open land and slopes.
- Publish failure examples along with the good ones.

We do not promise a target accuracy before testing.

## 8. Technology stack

| Area | Tools |
|---|---|
| Languages | Python, JavaScript |
| Model training | PyTorch, TerraTorch, segmentation-models-pytorch, scikit-learn |
| Models | TerraMind, Prithvi-EO-2.0, U-Net, Random Forest |
| Geospatial | Google Earth Engine (noncommercial), rasterio, GeoPandas, QGIS |
| Compute | Kaggle GPUs |
| Backend | FastAPI, Docker, GeoJSON |
| Viewer | Leaflet.js |
| Security | API keys, rate limiting, upload validation, signed model files, audit logs |
| Sharing | GitHub, Hugging Face |

## 9. Team

| Member | Planned focus |
|---|---|
| Thulasi | Security, API, model evaluation |
| Sudeeksha | Backend, data pipeline |
| Both | Model training, labelling, documentation |

## 10. Roadmap

1. Collect and prepare data.
2. Build the baseline and U-Net.
3. Fine-tune and compare foundation models.
4. Build the landslide layer.
5. Add the trust layer, API and viewer.
6. Talk to local users and test in Dakshina Kannada.
7. Explore whether it can grow into a startup.

## 11. Limitations

- Not an early warning system. Satellites pass only every few days.
- Radar is unreliable in many built-up, forested and steep areas.
- Susceptibility shows where slopes are prone, not when they will fail.
- Hand-made labels can contain mistakes.

## References

1. NRSC, Flood inundation maps: https://www.nrsc.gov.in/Floods_Inundation_2022
2. Wagner et al., Sentinel-1 Global Flood Monitoring service: https://elib.dlr.de/218412/1/1-s2.0-S0034425725005127-main.pdf
3. Kerala Kaumudi, parliamentary committee report on landslide warning (August 2026): https://keralakaumudi.com/en/en/kerala/general/parliamentary-committee-says-keralas-landslide-warning-system-has-technical-shortcomings-1790904
4. ETV Bharat, interview on Kerala landslide warning (August 2026): https://www.etvbharat.com/en/bharat/shifting-monsoon-patterns-increase-keralas-landslide-risk-expert-calls-for-smarter-warning-systems-enn26080305580
5. Prithvi-EO-2.0 Sen1Floods11 model card: https://huggingface.co/ibm-nasa-geospatial/Prithvi-EO-2.0-300M-TL-Sen1Floods11
6. NASA NTRS, satellite flood mapping across global events: https://ntrs.nasa.gov/api/citations/20260003287/downloads/Flood_manuscript_VK1.pdf
7. Szwarcman et al., Prithvi-EO-2.0: https://arxiv.org/pdf/2412.02732
8. Bonafilia et al., Sen1Floods11: https://github.com/cloudtostreet/Sen1Floods11
9. Vishnu et al., Satellite-based assessment of the August 2018 flood in Kerala: https://core.ac.uk/download/228306479.pdf
10. Hao et al., 2018 Kerala landslide inventory: https://essd.copernicus.org/articles/12/2899/2020/essd-12-2899-2020.html
11. Akhila et al., Landslide susceptibility in selected Kerala catchments: https://www.frontiersin.org/journals/earth-science/articles/10.3389/feart.2026.1741697/full

## Use of AI tools

| Tool | Used for |
|---|---|
| ChatGPT | Prompting |
| Claude | Research, planning and drafting documentation |
| Perplexity | Research |
| Gemini | Image generation |

These tools are not sources. The sources are listed above, and we are responsible for checking them. AI-generated images are never used as satellite data, evidence or results.
