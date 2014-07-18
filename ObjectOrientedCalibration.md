# Object-Oriented Calibration

## Measurement

## Analysis
To analyze a calibration file, type **`OOC_analyzeCal`** in Matlab's command window.

You will be prompted to enter a calibration file. A default calibration file `ViewSonicProbe` is shown between the square brackets. For illustration purposes, select this file by hitting enter. Otherwise, enter a different calibration file. 

There may be a number of different calibrations in the file, corresponding to different dates. Select one of them.

You will see an overview of the corresponding calibration.

> Calibration:
>   * Computer: nicolas's Manta, 10.9.3
>   * Screen: 2
>   * Monitor: NicolasViewSonic
>   * Video driver: object-oriented calibration
>   * Dac size: 8
>   * Frame rate: 60 hz
>   * Calibration performed by 
>   * Calibration performed on 06-Jun-2014  3:51:37 PM
>   * Calibration program: OOC_calibrateMonitor
>   * Comment: Nicolas Office ViewSonic (via new method)
>   * Calibrated device has 3 primaries
>   * Gamma fit type crtPolyLinear

Then you will be prompted, whether you want to refit the data. If you choose 1, you will be prompted to select a different data fitting method.

![test image](https://github.com/DavidBrainard/BrainardLabToolbox/blob/master/OOCalibrationToolbox/WikiFigures/Primary%20SPDs.png)