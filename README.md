# M42 Orion Nebula Astrophotography Data Analysis

Exploratory data analysis of the Orion Nebula (M42) using real astrophotography data captured over 3 nights from Saudi Arabia.

## Observation Details
- **Telescope:** Seestar S50
- **Location:** Saudi Arabia
- **Sessions:** 3 nights
- **Stacked Frames:** 1,253
- **Total Exposure:** ~3.5 hours
- **Stacking Software:** Siril 1.4.0

## Analysis
- Image stretching (Asinh + PercentileInterval)
- RGB channel comparison and distribution
- Brightness mapping
- Nebula contour mapping
- Automated star detection (97 stars)
- Star distribution and density heatmap
- Nearest neighbor distance analysis
- Trapezium Cluster identification
- Signal-to-Noise Ratio mapping

## Key Findings

- **Red channel dominance:** The Red channel showed significantly stronger emission than Green and Blue, consistent with M42's high hydrogen-alpha (Hα) content from ionized gas clouds.

- **97 stars detected** automatically using the DAOStarFinder algorithm, with peak brightness ranging from 0.20 to 0.92.

- **Star brightness distribution** is relatively uniform between 0.2 and 0.9, with mean and median both around 0.574 indicating a balanced mix of bright and faint stars.

- **Trapezium Cluster identified:** 15 stars were detected within the core region of M42, consistent with the known young open star cluster at the heart of the nebula.

- **Star clustering confirmed:** The densest concentration of stars aligns directly with the nebula core, visible in both the star distribution map and the KDE heatmap.

- **SNR analysis:** The nebula core has the lowest SNR (1.39) due to high brightness variation, while edge regions have the highest SNR (2.96) reflecting clean, low-noise sky background.

- **Nearest neighbor distance:** Average distance between stars is 68 pixels, with the closest pair only 1.4 pixels apart suggesting a dense stellar environment near the core.

## Tools
Python · astropy · numpy · matplotlib · photutils · scipy

## Data
FITS file captured and stacked by the author using a Seestar S50 smart telescope.
