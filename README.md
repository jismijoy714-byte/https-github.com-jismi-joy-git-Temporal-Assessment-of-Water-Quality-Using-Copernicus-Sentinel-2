Temporal-Assessment-of-Water-Quality-Using-Copernicus-Sentinel-2
A Google Earth Engine Based Analytical Dashboard utilizing Copernicus Sentinel-2 MSI Data

Overview
This repository hosts a cloud-native analytical dashboard built on Google Earth Engine (GEE). It leverages the Copernicus Sentinel-2 constellation to provide a high-frequency, multi-parametric assessment of inland and coastal water bodies.

Key Features
Multi-Parametric Monitoring: Automated calculation of Chlorophyll-a (NDCI), Turbidity (NDTI), and Colored Dissolved Organic Matter (CDOM).
Temporal Change Detection: Compares two user-defined periods (
T
1
 vs 
T
2
) to visualize ecological trends and degradation.
Vulnerability Hotspots: Automated flagging system for areas showing significant water quality decline.
Index	Name	Focus	Formula
NDCI	Normalized Difference Chlorophyll Index	Algae/Phytoplankton	
(
B
5
−
B
4
)
/
(
B
5
+
B
4
)
NDTI	Normalized Difference Turbidity Index	Suspended Sediment	
(
B
4
−
B
3
)
/
(
B
4
+
B
3
)
CDOM	Organic Proxy	Dissolved Organics	
B
3
/
B
4
NDWI	Water Mask	Aquatic Extraction	
(
B
3
−
B
8
)
/
(
B
3
+
B
8
)
Usage
Access: Copy the script in src/water_quality_gee.js into your GEE Code Editor.
Select Area: Use the geometry tools to draw a polygon over your study area (e.g., Valle Bertuzzi, Italy).
Configure Dates: Adjust the start and end dates for your Reference (
T
1
) and Comparison (
T
2
) periods in the UI panel.
Analyze: Run the script to generate interactive layers, change maps, and dynamic time-series charts.
Impact: Democratizing Environmental Engineering
Our solution democratizes environmental monitoring by removing infrastructure barriers. Using open Sentinel data, organizations and consultancies in any region can now perform water quality assessments for their specific study areas and timelines.

Academic Context
Developed as part of the course Copernicus Green Revolution (2025/2026) at Politecnico di Milano.
