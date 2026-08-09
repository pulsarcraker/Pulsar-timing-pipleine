# Pulsar Timing Pipeline

## Overview
This project implements a signal processing pipeline for detecting weak pulsar signals from noisy time-series data. It focuses on improving pulsar period estimation through phase folding and profile-based optimization techniques.

## Key Idea  
The correct pulsar period produces the sharpest folded pulse profile.  

This project:  
- Folds time-series data using an initial period estimate  
- Fits a Gaussian model to the pulse profile  
- Uses Full Width at Half Maximum (FWHM) as a sharpness metric  
- Searches for the period that minimizes FWHM, refining the pulsar period  
## Methods used 
### 1. Data Handling  
- Loads observational time-series data (or generates synthetic data if unavailable)
- Removes baseline noise using median filtering
### 2. Phase Folding  
- Converts time-series data into phase space using an estimated pulsar period
- Bins data into discrete phase intervals to construct a pulse profile
 ### 3. Gaussian Profile Fitting
- Fits a Gaussian model to the folded pulse profile
- Extracts key parameters such as amplitude, mean position, and width
### 4. Period Optimization
- Scans a range of trial periods around an initial estimate
- Selects the period that minimizes the Full Width at Half Maximum (FWHM)
### 5. Visualization
- Generates plots of folded pulse profiles
- Compares initial and optimized results
