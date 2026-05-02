# Annual NDVI Zonal Statistics

This code is a workflow for extracting annual Normalized Difference Vegetation Index (NDVI) statistics from Landsat satellite imagery using Google Earth Engine and linking those values to site-level observations collected in different years. The primary goal is to address a common issue in ecological and remote sensing analyses where field sampling years do not perfectly align with the availability of satellite data. To solve this, the workflow computes NDVI metrics for each available year and then assigns each observation the closest corresponding year of satellite-derived data.

The notebook calculates NDVI from Landsat 7 and Landsat 8 surface reflectance products and applies a harmonization step so that NDVI values are comparable across sensors. Annual composites are generated for each year (e.g., maximum NDVI), and zonal statistics are extracted for each polygon or buffer feature using Google Earth Engine. These statistics include metrics such as mean NDVI, maximum NDVI, standard deviation, and coefficient of variation (CV)

After generating yearly outputs, the workflow includes a post-processing step in Python that links each site (identified by a unique ID and a `year_media` column representing the sampling year) to the closest available Landsat year (`year_used`). For example, if a site was sampled in 1998, it will be matched to 1999, which is the first year of available Landsat 7 data. This allows for consistent comparison across sites even when sampling years differ. Additional metrics such as standardized values (e.g., z-scores of NDVI metrics within each year) can also be computed to compare sites relative to others in the same year.

The main file in this repository is `annual_zonal_stats.ipynb`, which contains the full workflow including data preparation, Earth Engine processing, and summary table creation. The code relies on the Earth Engine Python API and common data analysis libraries such as pandas. To run the notebook, users must install the required dependencies (`earthengine-api`, `pandas`) and authenticate their Earth Engine account. Users will also need to provide their own Earth Engine asset containing the polygon features (e.g., buffers or zones) and update file paths for local data storage.

Outputs from this workflow include annual zonal statistics tables (one per year) and a final summary table that contains the matched NDVI metrics for each site.

Important considerations include the fact that Landsat data begins in 1999, so earlier sampling years are automatically matched to 1999. Results are also sensitive to choices in cloud 
masking, seasonal filtering, and compositing methods, which may affect NDVI values. Users should review and adjust these parameters depending on their specific study area and research goals.

Rob Moore
Clark University
