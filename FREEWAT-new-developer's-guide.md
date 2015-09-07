The project version control is done with git, to get started with git please read [this](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).

The [github master branch](https://github.com/FREEWAT/freewat) is the reference. Please do not commit changes directly there. To include code in the master branch, use Pull Requests (PR) to have another developer peer-review the code prior to merging in master.

Development task will be managed by a specific branch. Therefore, in compliance with the Tasks of WP2,
number and type of branches are set according to the following list (partner responsible in bracket)
- Transport in vadose zone (TEA) in branch [transport_in_vadose_zone](https://github.com/FREEWAT/freewat/tree/transport_in_vadose_zone)
- Groundwater Management module (TEA) in branch [groundwater_management_module](https://github.com/FREEWAT/freewat/tree/groundwater_management_module)
- Calibration and Sensitivity analysis tools (TUDa) in branch [calibration_and_sensitivity_analysis_tools](https://github.com/FREEWAT/freewat/tree/calibration_and_sensitivity_analysis_tools)
- Irrigation management and crop modeling (SSSA) in branch [irrigation_management_and_crop_modeling](https://github.com/FREEWAT/freewat/tree/irrigation_management_and_crop_modeling)
- Pre-processing tools (IDAEA- CISIC) branch [preprocessing_tools](https://github.com/FREEWAT/freewat/tree/preprocessing_tools)
- Lake/aquifer interaction (SUPSI) branch [lake_aquifer_interaction](https://github.com/FREEWAT/freewat/tree/lake_aquifer_interaction)
- Pre-processing for time series analysis (SUPSI) in branch [preprocessing_for_time_series_analysis](https://github.com/FREEWAT/freewat/tree/preprocessing_for_time_series_analysis)


#QGIS plugins

The Graphical User Interface is structured around [QGIS](http://www.qgis.org/fr/site/) thanks to it's plugin mechanism. The plugins are written in python and the GUI heavilly relies on [Qt4](https://en.wikipedia.org/wiki/Qt_%28software%29).

In a nutshell, a python plugin is a directory where you will find at least 2 files:
  - __init__.py: in which a function that returns a plugin instance is defined.
  - metadata.txt: which describes the plugin and flags the directory as a plugin directory

## Python resources

If you need to learn python and you are in a hurry, then a crash course can be found [here](http://hetland.org/writing/instant-python.html). If you want a more "in depth" introduction than read [this](https://docs.python.org/2/tutorial/index.html).

Python has a lot of good practice that can be learned by using pylint on your code.

For more resources see the [Python development documentation]

## PyQt resources

For a quick overview see [here](https://www.safaribooksonline.com/blog/2014/01/22/create-basic-gui-using-pyqt/). The tutorial is useful because it presents the new signal/slot syntax and the direct use of .ui files (i.e. without the need of pyuic4).

Since Qt is written in C++, you wil often need to refer to the classes documentation that you will find [here](http://doc.qt.io/qt-4.8/).

For more resources see the []

## QGIS python plugins

The main developer resources is [here](http://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/)

For more resources see the [QGIS development documentation]

