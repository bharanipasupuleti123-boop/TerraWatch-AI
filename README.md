TerraWatch AI
Satellite-based environmental monitoring with geospatial analysis and machine-learning land-cover data.

TerraWatch AI helps users explore how land cover and vegetation indicators change between two observation periods. It combines Sentinel-2 satellite imagery, Dynamic World land-cover predictions, and geospatial analysis in an interactive web application.


Overview
Urban growth, vegetation loss, and changing environmental conditions can reshape ecosystems over time. Monitoring these changes across large areas requires repeated observations, consistent analysis, and clear supporting evidence.

TerraWatch AI provides a workflow for selecting an area, comparing two periods, reviewing satellite-derived indicators, and exploring possible land-cover changes. Results include source information, observation quality details, and limitations so that users can interpret the findings responsibly.
Key capabilities
- Area selection: Draw an area of interest on the map, enter longitude/latitude coordinates, or provide GeoJSON.
- Satellite comparison: Retrieve Sentinel-2 observations for a baseline period and a comparison period.
- Environmental indices: Calculate NDVI, NDBI, and NDMI from Sentinel-2 surface reflectance.
- Land-cover analysis: Explore Dynamic World predictions across nine land-cover classes.
- Change analysis: Compare index values, land-cover probabilities, and land-cover categories between periods.
- Interactive maps: View satellite and analysis layers using Leaflet.
- Evidence and quality information: Review observation dates, valid coverage, source datasets, analysis settings, and warnings.
- PDF reports: Download a report from a saved analysis.
- Saved analyses: Reopen a completed analysis using its analysis ID.
How it works
1. Choose an area. Draw a polygon or enter coordinates/GeoJSON.
2. Choose two periods. Select non-overlapping baseline and comparison date ranges. Comparable seasonal windows are recommended.
3. Select analysis modules. Choose environmental indices, land-cover comparison, and/or change detection.
4. Run the analysis. FastAPI coordinates the request and Google Earth Engine processes the satellite collections.
5. Review the results. Explore maps, charts, measured areas, evidence details, and limitations.
6. Save or export. Retrieve a saved result or download its PDF report.
Data sources
Dataset	Earth Engine collection	Use in TerraWatch AI
Sentinel-2 Surface Reflectance Harmonized	COPERNICUS/S2_SR_HARMONIZED	Multispectral imagery and environmental indices
Dynamic World V1	GOOGLE/DYNAMICWORLD/V1	Nine-class land-cover predictions and class probabilities
Google Earth Engine is used to access and process these datasets. It is the processing platform, not the producer of the satellite observations.
Dynamic World classes
Water · Trees · Grass · Flooded vegetation · Crops · Shrub and scrub · Built area · Bare ground · Snow and ice
Analysis methods
Sentinel-2 environmental indices
TerraWatch AI calculates three normalized indices from Sentinel-2 surface reflectance:
Index	Formula	Intended use
NDVI	(B8 - B4) / (B8 + B4)	Vegetation greenness
NDBI	(B11 - B8) / (B11 + B8)	Supporting analysis of built-up surfaces
NDMI	(B8 - B11) / (B8 + B11)	Vegetation moisture-related indicator
Zero-denominator pixels are masked, and source-data and Scene Classification Layer masks are preserved. The analysis uses a consistent 20 m equal-area grid for the Sentinel-2 indices so that the 10 m and 20 m bands can be compared on a common grid.
Dynamic World land cover
Dynamic World provides a probability for each of its nine land-cover classes at 10 m resolution. TerraWatch AI summarizes these probabilities for each selected period and derives a dominant class for map display and comparison.

The project uses this existing pretrained classification product; it does not claim to have trained a new deep-learning model.
Change detection
The analysis compares the selected periods and can report:
- Differences in NDVI, NDBI, NDMI, and selected Dynamic World probabilities.
- Changes in predicted land-cover composition.
- Possible transitions between land-cover classes.
- Affected areas calculated using Earth Engine pixel-area measurements.
- Evidence factors and warnings that help explain the result.
The Dynamic World transition endpoint compares the dominant class from each period on a common valid-pixel mask and reports an 81-category transition matrix. Pixels without valid observations in both periods are excluded from the comparison.
Interpreting results responsibly
TerraWatch AI is an environmental monitoring and decision-support tool. Its outputs are satellite-derived measurements and model predictions—not automatic proof of environmental cause or legal conclusions.

Keep these points in mind when interpreting results:
- A decline in NDVI does not by itself prove deforestation. Seasonal vegetation changes, agriculture, moisture, and other factors can affect the index.
- A transition to the built-area class does not by itself confirm construction or illegal development. Bare soil and other surfaces can produce similar spectral responses.
- Dynamic World class probabilities are model outputs, not validated accuracy scores for a particular study area.
- Probability-weighted class areas are expected areas derived from model probabilities; they are different from hard classified areas.
- Cloud filtering, valid-pixel coverage, observation count, and seasonal comparability affect the strength of an analysis.
- The evidence-strength assessment is an ordinal summary of data availability, quality, persistence, indicator agreement, and seasonal comparability. It is not a statistical probability.
- Satellite observations alone cannot establish that climate change caused a specific local change.
Findings should be reviewed with suitable reference data and, where appropriate, field observations or expert assessment.
Screenshots
The screenshots below show the application interface. An empty-state or sample-mode screenshot is an interface example, not evidence of a completed satellite analysis.
Application overview	Satellite explorer
	
Getting started
Requirements
- Windows, macOS, or Linux
- Python 3.12 or a compatible Python version supported by the backend dependencies
- Node.js and npm
- A Google Cloud project with Earth Engine enabled for live satellite analysis
- Local Earth Engine authentication for the Google account that has access to that project
The FastAPI health endpoint and automated tests can run without Earth Engine credentials. Live satellite analysis requires a correctly configured and authenticated Earth Engine project.
1. Clone the repository
git clone <YOUR_PUBLIC_GITHUB_REPOSITORY_URL>
cd TerraWatch-AI
Replace the repository URL with the actual public GitHub URL.
2. Configure environment variables
Create a root .env file from the example:
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
Set the values required for your local setup:
FRONTEND_ORIGIN=http://localhost:5173
EE_PROJECT_ID=your-earth-engine-enabled-google-cloud-project-id
MAX_AOI_AREA_SQUARE_KM=10000
VITE_API_BASE_URL=http://localhost:8000/api/v1
EE_PROJECT_ID is the Google Cloud project ID, not its display name or project number. The backend reads the root .env file when started from the backend directory.

Optional settings can configure the SQLite database path and the default study area and periods used by the Dynamic World transition endpoint. See .env.example for the available variables.

Security: Do not commit .env files, Earth Engine credentials, tokens, or private keys. VITE_API_BASE_URL is public frontend configuration and must not contain secrets.
3. Set up and authenticate Earth Engine
1. Register or enable Earth Engine for your Google Cloud project using the official Earth Engine registration guide.
2. Ensure the Google account used locally has access to the selected Cloud project.
3. Open PowerShell in the project root and authenticate with the Earth Engine Python API from the backend environment:
   
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
earthengine authenticate

Complete the browser sign-in. If your system uses a different compatible Python version, create the virtual environment with that installed version instead of py -3.12.
5. Confirm that the root .env contains the correct EE_PROJECT_ID.
6. Start the backend and check the Earth Engine status endpoint, described below.
Earth Engine is initialized lazily by the backend. The status endpoint performs a lightweight server-side request to verify connectivity; it does not retrieve satellite collections.
4. Start the backend
Open a PowerShell terminal:

cd backend
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

If PowerShell activation is unavailable, run the virtual environment's interpreter directly:

cd backend
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

Useful backend URLs:
- Health: http://127.0.0.1:8000/api/v1/health
- Earth Engine status: http://127.0.0.1:8000/api/v1/earth-engine/status
- API documentation: http://127.0.0.1:8000/docs
5. Start the frontend
Open a second terminal from the project root:

cd frontend
npm install
npm run dev

Open the local URL printed by Vite (normally http://localhost:5173).

Keep the backend and frontend running in separate terminals. If port 8000 is already in use, check whether a TerraWatch backend is already running before starting another instance.
Running an analysis
In the application:
1. Open Satellite explorer.
2. Draw an area on the map, enter longitude/latitude pairs, or paste a GeoJSON Polygon.
3. Choose a baseline period and a later, non-overlapping comparison period.
4. Select the analysis modules.
5. Submit the request and review the returned results and data-quality information.
The coordinate input accepts newline-separated longitude, latitude pairs or GeoJSON Polygon/Feature data. Polygon coordinates use the GeoJSON order: longitude first, latitude second. The default maximum area is 10,000 km² and can be changed with MAX_AOI_AREA_SQUARE_KM.
Example API request
The integrated analysis endpoint is POST /api/v1/analyses.
{
  "area_of_interest": {
    "type": "Polygon",
    "coordinates": [
      [
        [78.47, 17.37],
        [78.50, 17.37],
        [78.50, 17.40],
        [78.47, 17.40],
        [78.47, 17.37]
      ]
    ]
  },
  "baseline_start_date": "2024-11-01",
  "baseline_end_date": "2024-11-30",
  "comparison_start_date": "2025-11-01",
  "comparison_end_date": "2025-11-30",
  "requested_analysis_modules": [
    "indices",
    "land_cover",
    "change_detection"
  ]
}
The API validates geometry, coordinate ranges, date ordering, module selection, and AOI size. Date ranges supplied to the API are inclusive; the backend handles the date filtering required by Earth Engine.
API overview
Method	Endpoint	Description
GET	/api/v1/health	Check API health
GET	/api/v1/earth-engine/status	Check Earth Engine readiness
POST	/api/v1/analyses	Run and save an environmental comparison
GET	/api/v1/analyses/{analysis_id}	Retrieve a saved analysis
GET	/api/v1/analyses/{analysis_id}/report.pdf	Download a saved analysis report
POST	/api/v1/satellite/sentinel-2/retrieve	Retrieve Sentinel-2 composites and index results
POST	/api/v1/satellite/dynamic-world/transitions	Run the Dynamic World transition analysis
Interactive request and response schemas are available at /docs while the backend is running.
Reports and saved analyses
Completed analyses are stored in SQLite. The default database location is backend/data/analyses.sqlite3; ANALYSIS_DATABASE_PATH can be used to select another location.

Each saved analysis has an ID. Keep that ID if you want to reopen the result later. Loading a saved analysis and generating its PDF use the stored result and do not rerun the satellite processing.

Earth Engine map tile URLs are temporary and may expire. If a saved map layer is no longer available, the report can show the AOI outline instead. The report identifies this fallback rather than presenting it as satellite imagery.
Sample mode
The Overview page includes a Load sample data option to demonstrate the interface when live analysis is unavailable. Sample values are synthetic UI examples, are clearly labelled in the application, and are not environmental measurements or evidence.

Sample mode does not submit an analysis request, save a real analysis, or enable PDF report generation. Use a live Earth Engine analysis for genuine satellite-derived results.
Testing
Run backend tests from the backend directory:
python -m pytest -q
Run frontend checks from the frontend directory:
npm run lint
npm test
npm run build
Unit tests mock external Earth Engine calls. A passing test suite does not replace a live integration test with an authenticated Earth Engine project and available satellite observations.
Project documentation
- [Application architecture](docs/architecture.md)
- [Competition demonstration guide](docs/competition-demo.md)
- Environment variable example
Data attribution
- Sentinel-2 Surface Reflectance Harmonized: Copernicus / European Space Agency. Earth Engine dataset documentation · Copernicus Sentinel Data Legal Notice.
- Dynamic World V1: Produced for the Dynamic World Project by Google in partnership with National Geographic Society and the World Resources Institute; licensed under CC BY 4.0. Required attribution: “This dataset is produced for the Dynamic World Project by Google in partnership with National Geographic Society and the World Resources Institute.” Earth Engine dataset documentation · Brown et al. (2022), Scientific Data.
- Map basemap: © OpenStreetMap contributors. Attribution is displayed on the map.
Dynamic World includes modified Copernicus Sentinel data. Map tiles are delivered through Google Earth Engine and may use temporary URLs.
License
No license has been specified in this repository. Add a LICENSE file before describing the project as open source or permitting reuse.
