# Does Spectral Diversity Just Measure When Leaves Drop?

## About the Project

This project explores the relationship between seasonal vegetation changes and spectral diversity using Sentinel-2 satellite imagery and Google Earth Engine.

The study focuses on an area near Sohna, Haryana, India, using satellite observations from 2025.

## My Research Journey

The idea for this project started with a simple question:

**Does spectral diversity actually tell us something about vegetation diversity, or is it partly influenced by seasonal changes such as leaves shedding?**

I wanted to explore this question using satellite data rather than relying only on theoretical explanations.

I started by exploring Google Earth Engine and understanding how satellite imagery could be used to study vegetation. Since I was new to remote sensing, I first had to understand concepts such as spectral bands, NDVI, cloud masking and vegetation indices.

I selected an area near Sohna, Haryana, as my study area and worked with Sentinel-2 satellite imagery from 2025.

As I progressed, I experimented with:
- **NDVI:** To observe monthly changes in vegetation.
- **PCA:** To reduce the dimensionality of spectral data and identify major patterns.
- **K-Means Clustering:** To group pixels with similar spectral characteristics.
- **Spectral Diversity Estimation:** To explore local variation in PCA scores.
- **Correlation Analysis:** To investigate whether areas with greater seasonal low-NDVI observations also showed differences in spectral diversity.

One important learning was that satellite data does not always tell us exactly what is happening on the ground. For example, low NDVI does not necessarily mean leaves have fallen. It can also be influenced by bare soil, agriculture, drought or sparse vegetation.

This made me realise that research is not just about getting results; it is also about questioning what those results actually mean.

This project is my first step into remote sensing and research. It helped me explore how programming, data analysis and environmental questions can come together.

## Objectives

- Analyse monthly vegetation changes using NDVI.
- Apply Principal Component Analysis (PCA) to satellite spectral bands.
- Use K-Means clustering to identify spectral groups.
- Estimate spatial spectral diversity using PCA score variance.
- Explore the relationship between spectral diversity and a low-NDVI seasonal proxy.

## Technologies Used

- Python
- Google Colab
- Google Earth Engine
- Sentinel-2
- NumPy and Pandas
- Scikit-learn
- Matplotlib and Seaborn

## Methodology

1. Collect Sentinel-2 surface reflectance imagery.
2. Apply cloud masking.
3. Generate satellite composites.
4. Calculate monthly NDVI.
5. Perform PCA and K-Means clustering.
6. Calculate spatial spectral variation.
7. Compare spectral diversity with the seasonal vegetation proxy.

## Limitations

Low NDVI does not directly confirm leaf shedding. Spectral diversity is an exploratory measure of spectral variation and does not directly represent species diversity.

The findings should be interpreted as preliminary and specific to the selected study area and period.

## What I Learned

- Working with Google Earth Engine and satellite datasets.
- Understanding how spectral bands represent different surface properties.
- Applying Python libraries for geospatial data analysis.
- Using PCA and clustering for exploratory data analysis.
- Interpreting results carefully instead of assuming correlation means causation.
- Understanding the importance of limitations and assumptions in research.

## Project Status

Exploratory research in progress.
