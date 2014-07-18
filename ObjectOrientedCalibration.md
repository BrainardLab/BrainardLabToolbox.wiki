# Object-Oriented Calibration

## A. Overview and code organization

The `OOCalibrationToolbox` is a collection of Matlab classes and executive scripts for measuring and analyzing radiometric data from different display systems (such as an LCD panel driven by the MGL-graphics library) obtained using different measurement devices (such as the PR-650 spectro-radiometer). 

The measurement code consists of two abstract classes.
* the **`@Radiometer`** class, which defines the basic behavior of an object that interfaces with radiometric measurement device
* the **`@Calibrator`** class, which defines the basic behavior of a object that interfaces with a display system using calls to a rendering library

To program a calibration procedure using a specific device, e.g., the PR-650 spectro-radiometer, and a specific rendering library, e.g., the MGL graphics library, we use the **`@PR650dev`** subclass, which is derived from the **`@Radiometer`** class,  and the **`@MGLCalibrator`** subclass, which is derived from **`@Calibrator`** class.
These subclasses, inherit their basic functionality from their parent classes, and have additional functionality, specific to the PR650 spectra-radiometer and the MGL graphics library, specifically.

## B. Conducting a calibration
The **`OOC_calibrateMonitor.m`** script demonstrates how to use a **`@PR650dev`** object and an **`@MGLcalibrator`** object to conduct a calibration protocol.

## C. Analyzing calibration files
Data analysis is handled by the **`@CalibratorAnalyzer`** class. The **`OOC_analyzeCal.m`** script demonstrates how to use a @CalibratorAnalyzer object to analyze a calibration file.

In Matlab's command window type **`OOC_analyzeCal`**. You will be prompted to enter a calibration file. A default calibration file will be shown between the square brackets. For illustration purposes, hit enter to select this default file. Otherwise, enter a different calibration file. 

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

Next, you will be prompted, whether you want to refit the data. Hit enter to continue with the data as they were fitted during the calibration phase, or enter 1 to refit the data. In the latter case, you will be prompted to enter different data fitting parameters. Next, the calibration data will are displayed in three multi-panel figure groups. 

========
**1. Essential data figure group**

The first figure group contains a basic characterization of the examined display. Data are displayed according to the following 3x3 panel configuration:
* (1,1): Gamma functions for the display's primaries 
* (1,2): Spectral power distributions (SPDs) of the display's primaries
* (1,3): SPD of the ambient light
* (2,1): Stability of the SPD of the display's red primary at different intensity levels
* (2,2): Stability of the SPD of the display's green primary at different intensity levels
* (2,3): Stability of the SPD of the display's blue primary at different intensity levels
* (3,1): CIE chromaticity coordinates of the display's primaries
* (3,2): Stability of the CIE chromaticity coordinates at different intensity levels
* (3,3): Repeatability of the measurements
 
![Essential data figure group](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/EssentialData.png)

========
**2. Linearity checks figure group**

The second figure group contains assessments of linearity of summation of the primaries in the examined display. Data are displayed according to the following 3x2 panel configuration:
* (1,1): Correspondence between nominal and measured xy (chromaticity) and Y (luminance) for the set of examinedRGB stimuli
* (1,2): Deviation b/n measured & nominal xyY values, as a function of the nominal Y value for the set of examined RGB stimuli
* (2,1): Comparison of measured and predicted SPDs for the RGB = (1.0 1.0 1.0) stimulus
* (2,2): Comparison of measured and predicted SPDs for the RGB = (.75 .75 .75) stimulus
* (3,1): Comparison of measured and predicted SPDs for the RGB = (.50 .50 .50) stimulus
* (3,2): Comparison of measured and predicted SPDs for the RGB = (.25 .25 .25) stimulus
 
![Linearity checks figure group](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/LinearityChecks.png)

========
**3. Background effects figure group**

The third figure group contains assessments of the effects of a background stimulus on the spectral composition of a centrally located stimulus. Data are displayed according to the following 3x2 panel configuration:
* (1,1): SPDs of an RGB = (1.0 1.0 1.0) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
* (1,2): SPDs of an RGB = (0.5 0.5 0.5) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
* (2,1): SPDs of an RGB = (0.5 0.0 0.0) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
* (2,2): SPDs of an RGB = (0.0 0.5 0.0) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
* (3,1): SPDs of an RGB = (0.0 0.0 0.5) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
* (3,2): SPDs of an RGB = (0.0 0.0 0.0) center stimulus obtained with different background RGB stimuli (background RGB values shown in the legend)
 
![Linearity checks figure group](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/BackgroundEffects.png)

=======
### Saving figures

You can save any of the displayed figures by pressing the corresponding Export button, located in the lower-left corner. A PNG version of the figure will be saved in a subdirectory within the directory containing the imported calibration file. The exact location of the file will be shown in a message box that pops-up after the figure is saved. An example of an exported figure is shown below.

![test image](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/Primary%20SPDs.png)