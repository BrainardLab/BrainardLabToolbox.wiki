# Object-Oriented Calibration

## Measurement

## Analysis
To analyze a calibration file, type **`OOC_analyzeCal`** in Matlab's command window.

You will be prompted to enter a calibration file. A default calibration file will be shown between the square brackets. For illustration purposes, hit enter to select this default file. Otherwise, enter a different calibration file. 

A calibration file may contain a number of calibrations, each corresponding to a different calibration date. Select one of them to import. A summary of the imported calibration will be displayed in Matlab's window, as shown below.
> Calibration:
>   * Computer: nicolas's Manta, 10.9.3
>   * Screen: 2
>   * Monitor: NicolasViewSonic
>   * Video driver: object-oriented calibration
>   * Dac size: 8
>   * Frame rate: 60 hz
>   * Calibration performed by: NPC
>   * Calibration performed on 06-Jun-2014  3:51:37 PM
>   * Calibration program: OOC_calibrateMonitor
>   * Comment: Nicolas Office ViewSonic (via new method)
>   * Calibrated device has 3 primaries
>   * Gamma fit type crtPolyLinear

Next, you will be prompted, whether you want to refit the data. Hit enter to continue with the data as they were fitted during the calibration phase, or enter 1 to refit the data. In the latter case, you will be prompted to enter different data fitting parameters.

The analyzed data will then be displayed in three multi-panel groups of figures. The first group, labeled **Essential Data**, contains data from the basic measurements of the characterized display, arranged in a 3x3 panel configuration:
* (1,1). gamma functions for the display's primaries 
* spectral power distributions (SPDs) of the display's primaries
* SPD of the ambient light
* stability of the display's primaries SPDs at different intensity levels
* CIE chromaticity coordinates of the display's primaries
* stability of the CIE chromaticity coordinates at different intensity levels
* repeatability of the measurements
 
### Essential Data group
![Essential Data GroupFigure](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/EssentialData.png)


![test image](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/Primary%20SPDs.png)