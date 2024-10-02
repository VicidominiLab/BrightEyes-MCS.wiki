<a id="compile_cython"></a>

# compile\_cython

<a id="compile_cython.build_cython_with_vs"></a>

#### build\_cython\_with\_vs

```python
def build_cython_with_vs()
```

Builds the Cython part of the code using Visual Studio (MSVC).

<a id="compile_cython.build_cython_with_msys2"></a>

#### build\_cython\_with\_msys2

```python
def build_cython_with_msys2(msys2_path)
```

Builds the Cython part of the code using MSYS2 (mingw32).

<a id="create_links"></a>

# create\_links

<a id="create_links.path"></a>

#### path

This is where the shortcut will be created

<a id="create_links.target"></a>

#### target

directory to which the shortcut is created

<a id="create_links.path"></a>

#### path

This is where the shortcut will be created

<a id="download_firmware"></a>

# download\_firmware

<a id="brighteyes_mcs"></a>

# brighteyes\_mcs

<a id="brighteyes_mcs.dumm"></a>

# brighteyes\_mcs.dumm

<a id="brighteyes_mcs.gui.console_widget"></a>

# brighteyes\_mcs.gui.console\_widget

<a id="brighteyes_mcs.gui.console_widget.ConsoleWidget"></a>

## ConsoleWidget Objects

```python
class ConsoleWidget(RichJupyterWidget)
```



<a id="brighteyes_mcs.gui.console_widget.ConsoleWidget.push_vars"></a>

#### push\_vars

```python
def push_vars(variableDict)
```

Given a dictionary containing name / value pairs, push those variables
to the Jupyter console widget

<a id="brighteyes_mcs.gui.console_widget.ConsoleWidget.clear"></a>

#### clear

```python
def clear()
```

Clears the terminal

<a id="brighteyes_mcs.gui.console_widget.ConsoleWidget.print_text"></a>

#### print\_text

```python
def print_text(text)
```

Prints some plain text to the console

<a id="brighteyes_mcs.gui.console_widget.ConsoleWidget.execute_command"></a>

#### execute\_command

```python
def execute_command(command, hidden=False)
```

Execute a command in the frame of the console widget

<a id="brighteyes_mcs.gui.dfd_widget"></a>

# brighteyes\_mcs.gui.dfd\_widget

<a id="brighteyes_mcs.gui.dfd_widget.showFLIM"></a>

#### showFLIM

```python
def showFLIM(intensity,
             lifetime,
             bounds_Tau=None,
             bounds_Int=None,
             satFactor=0.657,
             outOfBoundsHue=0.8,
             invertColormap=False,
             fig=None)
```

Display together the lifetime and intensity images with a proper colormap.
Referring to the HSV color model:
Intensity values are mapped in Value
Lifetime values are mapped in Hue
If the lifetime of a pixel is outside the interval [minInt, maxInt],
that pixel is rendered with Hue outOfBoundsHue (default: violet)

Input parameters
intensityIm:        Pixel values are photon counts.
lifetimeIm:         Pixel values are lifetime values.

bounds_Tau
    minTau:             minimum lifetime value of the colorbar
    maxTau:             maximum lifetime value of the colorbar
bounds_Int
    minInt:             minimum intensity value of the colorbar
    maxInt:             maximum intensity value of the colorbar
invertColormap:     (False)
outOfBoundsHue:      Hue to render the out of bounds pixels (0.8)
satFactor:           The span of the Hue space (0.657)

Last Modified May 2022 by Alessandro Zunino
Based on the MATLAB function written by Giorgio Tortarolo

<a id="brighteyes_mcs.gui.dfd_widget_design"></a>

# brighteyes\_mcs.gui.dfd\_widget\_design

<a id="brighteyes_mcs.gui.dict_to_tree"></a>

# brighteyes\_mcs.gui.dict\_to\_tree

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel"></a>

## TreeModel Objects

```python
class TreeModel(QAbstractItemModel)
```

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.index"></a>

#### index

```python
def index(row, column, index=QModelIndex())
```

Returns the index of the item in the model specified by the given row, column and parent index

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.parent"></a>

#### parent

```python
def parent(index)
```

Returns the parent of the model item with the given index
If the item has no parent, an invalid QModelIndex is returned

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.rowCount"></a>

#### rowCount

```python
def rowCount(index=QModelIndex())
```

Returns the number of rows under the given parent
When the parent is valid it means that rowCount is returning the number of children of parent

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.columnCount"></a>

#### columnCount

```python
def columnCount(index=QModelIndex())
```

Returns the number of columns for the children of the given parent

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.data"></a>

#### data

```python
def data(index, role=Qt.DisplayRole)
```

Returns the data stored under the given role for the item referred to by the index

<a id="brighteyes_mcs.gui.dict_to_tree.TreeModel.headerData"></a>

#### headerData

```python
def headerData(section, orientation, role=Qt.DisplayRole)
```

Returns the data for the given role and section in the header with the specified orientation

<a id="brighteyes_mcs.gui.main_window"></a>

# brighteyes\_mcs.gui.main\_window

main_window.py: BrightEyes-MCS - MainWindow.

<a id="brighteyes_mcs.gui.main_window.PluginSignals"></a>

## PluginSignals Objects

```python
class PluginSignals(QObject)
```

Class for defining custom signals for the plugins

<a id="brighteyes_mcs.gui.main_window.MainWindow"></a>

## MainWindow Objects

```python
class MainWindow(QMainWindow)
```

Main window class for the BrightEyes-MCS application.

**Attributes**:

- `http_server_thread` _FastAPIServerThread_ - Thread for the HTTP server.
- `guiReadyFlag` _bool_ - Flag indicating if the GUI is ready.
- `init_ready` _bool_ - Flag indicating if the initialization is ready.
- `splash` _QSplashScreen_ - Splash screen for the application.

<a id="brighteyes_mcs.gui.main_window.MainWindow.httpServerCheckBoxChanged"></a>

#### httpServerCheckBoxChanged

```python
@Slot()
def httpServerCheckBoxChanged()
```

Slot for the HTTP server checkbox changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.httpApiServer_start"></a>

#### httpApiServer\_start

```python
def httpApiServer_start()
```

Starts the FastAPI HTTP server

<a id="brighteyes_mcs.gui.main_window.MainWindow.httpApiServer_stop"></a>

#### httpApiServer\_stop

```python
def httpApiServer_stop()
```

Stops the FastAPI HTTP server

<a id="brighteyes_mcs.gui.main_window.MainWindow.configuration_helper_init"></a>

#### configuration\_helper\_init

```python
def configuration_helper_init()
```

Return a dictionary with the configuration helper for the GUI elements
They are used both for configuration saving and loading, and macros.

<a id="brighteyes_mcs.gui.main_window.MainWindow.setupAnalogOutputGUI"></a>

#### setupAnalogOutputGUI

```python
def setupAnalogOutputGUI()
```

Build the Analog Output GUI menu

<a id="brighteyes_mcs.gui.main_window.MainWindow.analogOutChanged"></a>

#### analogOutChanged

```python
@Slot()
def analogOutChanged()
```

Slot for the Analog Output changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.laserChanged"></a>

#### laserChanged

```python
@Slot()
def laserChanged()
```

Slot for the Laser changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.table_keyPressEvent"></a>

#### table\_keyPressEvent

```python
@Slot()
def table_keyPressEvent(event)
```

Slot for the table key pressed

<a id="brighteyes_mcs.gui.main_window.MainWindow.traceReset"></a>

#### traceReset

```python
@Slot()
def traceReset()
```

Slot for the trace reset event
It resets the time trace

<a id="brighteyes_mcs.gui.main_window.MainWindow.FCSReset"></a>

#### FCSReset

```python
@Slot()
def FCSReset()
```

Slot for the FCS reset event.

<a id="brighteyes_mcs.gui.main_window.MainWindow.table_markers_keyPressEvent"></a>

#### table\_markers\_keyPressEvent

```python
@Slot()
def table_markers_keyPressEvent(event)
```

Slot for the table of the markers when a key pressed
It handles the delete key

<a id="brighteyes_mcs.gui.main_window.MainWindow.traceClicked"></a>

#### traceClicked

```python
@Slot()
def traceClicked(event)
```

Slot for the time trace clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_path_ttm"></a>

#### cmd\_path\_ttm

```python
@Slot()
def cmd_path_ttm()
```

Slot for the TTM path command

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_path_destinationfolder"></a>

#### cmd\_path\_destinationfolder

```python
@Slot()
def cmd_path_destinationfolder()
```

Slot for the data destination folder command

<a id="brighteyes_mcs.gui.main_window.MainWindow.numberChannelsChanged"></a>

#### numberChannelsChanged

```python
@Slot()
def numberChannelsChanged()
```

Slot for the number of channels changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_filename"></a>

#### cmd\_filename

```python
@Slot()
def cmd_filename()
```

Slot for selecting the filename

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_moveToSelectedRowMarker"></a>

#### cmd\_moveToSelectedRowMarker

```python
@Slot()
def cmd_moveToSelectedRowMarker()
```

Slot for moving to the selected row marker

<a id="brighteyes_mcs.gui.main_window.MainWindow.moveToSelectedColumnFCS"></a>

#### moveToSelectedColumnFCS

```python
def moveToSelectedColumnFCS(k)
```

Set the GUI configuration to the selected column in the Macro/FCS table

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_moveToSelectedColumnFCS"></a>

#### cmd\_moveToSelectedColumnFCS

```python
@Slot()
def cmd_moveToSelectedColumnFCS(k=None)
```

Set the GUI configuration to the current column in the Macro/FCS table

<a id="brighteyes_mcs.gui.main_window.MainWindow.prova"></a>

#### prova

```python
@Slot()
def prova(ev)
```

dummy button

<a id="brighteyes_mcs.gui.main_window.MainWindow.getTabWinMinimization"></a>

#### getTabWinMinimization

```python
@Slot()
def getTabWinMinimization(widget, event)
```

Slot for the tab window minimization event

<a id="brighteyes_mcs.gui.main_window.MainWindow.tabDoubleClick"></a>

#### tabDoubleClick

```python
@Slot()
def tabDoubleClick(number)
```

Slot for the tab double click event: it moves the tab to a new window

<a id="brighteyes_mcs.gui.main_window.MainWindow.guiReadyEvent"></a>

#### guiReadyEvent

```python
def guiReadyEvent()
```

Slot for the GUI ready event, normally called when the GUI is ready to be used

<a id="brighteyes_mcs.gui.main_window.MainWindow.showEvent"></a>

#### showEvent

```python
@Slot()
def showEvent(event)
```

Overridden showEvent method for generating the GUI ready event

<a id="brighteyes_mcs.gui.main_window.MainWindow.ask_to_save_cfg_as_permanent"></a>

#### ask\_to\_save\_cfg\_as\_permanent

```python
def ask_to_save_cfg_as_permanent(file_cfg_nicer)
```

Message box to ask if the configuration file should be saved as permanent

<a id="brighteyes_mcs.gui.main_window.MainWindow.bit_file_clicked"></a>

#### bit\_file\_clicked

```python
@Slot()
def bit_file_clicked()
```

Slot for the selecting the bitfile of the 1st FPGA

<a id="brighteyes_mcs.gui.main_window.MainWindow.bit_file_clicked2"></a>

#### bit\_file\_clicked2

```python
@Slot()
def bit_file_clicked2()
```

Slot for the selecting the bitfile of the 2nd FPGA

<a id="brighteyes_mcs.gui.main_window.MainWindow.checkDefaultCfg"></a>

#### checkDefaultCfg

```python
def checkDefaultCfg(default_name="cfg/current_system")
```

Check if the default configuration file exists

<a id="brighteyes_mcs.gui.main_window.MainWindow.setNewDefaultCfg"></a>

#### setNewDefaultCfg

```python
def setNewDefaultCfg(default_cfg, default_name="cfg/current_system")
```

Set a new default configuration file

<a id="brighteyes_mcs.gui.main_window.MainWindow.getGUI_data"></a>

#### getGUI\_data

```python
def getGUI_data()
```

Get the GUI data and return it as a dictionary

<a id="brighteyes_mcs.gui.main_window.MainWindow.setGUI_data"></a>

#### setGUI\_data

```python
def setGUI_data(configuration={})
```

Set the GUI data from a dictionary (it can be also a partial configuration)

<a id="brighteyes_mcs.gui.main_window.MainWindow.delete_list_file"></a>

#### delete\_list\_file

```python
@Slot()
def delete_list_file()
```

delete the selected files in the list

<a id="brighteyes_mcs.gui.main_window.MainWindow.copy_list_file"></a>

#### copy\_list\_file

```python
@Slot()
def copy_list_file()
```

Actually is "cut" the files ready to be "paste" in some folder

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_load_plugin"></a>

#### cmd\_load\_plugin

```python
@Slot()
def cmd_load_plugin()
```

Load the selected plugin

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_close_plugin"></a>

#### cmd\_close\_plugin

```python
@Slot()
def cmd_close_plugin()
```

Close the selected plugin

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_update_plugin_list"></a>

#### cmd\_update\_plugin\_list

```python
@Slot()
def cmd_update_plugin_list()
```

Update the plugin list

<a id="brighteyes_mcs.gui.main_window.MainWindow.axesRangeChanged"></a>

#### axesRangeChanged

```python
@Slot()
def axesRangeChanged(ev=None)
```

Slot for the axes range changed event, when the range of the axes of the Image Preview is changed

<a id="brighteyes_mcs.gui.main_window.MainWindow.closeEvent"></a>

#### closeEvent

```python
@Slot()
def closeEvent(event)
```

Overridden closeEvent method for closing the application

<a id="brighteyes_mcs.gui.main_window.MainWindow.bitfile_check"></a>

#### bitfile\_check

```python
def bitfile_check(path)
```

Check if the bitfile exists

<a id="brighteyes_mcs.gui.main_window.MainWindow.connectFPGA"></a>

#### connectFPGA

```python
def connectFPGA()
```

Connect to the FPGA(s)

<a id="brighteyes_mcs.gui.main_window.MainWindow.setRegistersDict"></a>

#### setRegistersDict

```python
def setRegistersDict(myconf)
```

Set the registers dictionary which is mapped to the FPGA

<a id="brighteyes_mcs.gui.main_window.MainWindow.panoramaButton"></a>

#### panoramaButton

```python
@Slot()
def panoramaButton()
```

Slot for the panorama button event
It copy the current image to the panorama image place

<a id="brighteyes_mcs.gui.main_window.MainWindow.AutoRange_im_widget"></a>

#### AutoRange\_im\_widget

```python
def AutoRange_im_widget()
```

Auto range the image widget

<a id="brighteyes_mcs.gui.main_window.MainWindow.updateRoiPanaorama"></a>

#### updateRoiPanaorama

```python
def updateRoiPanaorama()
```

update the panorama ROI

<a id="brighteyes_mcs.gui.main_window.MainWindow.roiModified"></a>

#### roiModified

```python
def roiModified(event)
```

roiModified event - DUMMY

<a id="brighteyes_mcs.gui.main_window.MainWindow.setSelectedChannel"></a>

#### setSelectedChannel

```python
def setSelectedChannel(ch)
```

set the selected channel

<a id="brighteyes_mcs.gui.main_window.MainWindow.about"></a>

#### about

```python
@Slot()
def about()
```

Show the about dialog box with license

<a id="brighteyes_mcs.gui.main_window.MainWindow.imageMoved"></a>

#### imageMoved

```python
def imageMoved(event)
```

image moved event

<a id="brighteyes_mcs.gui.main_window.MainWindow.imageClicked"></a>

#### imageClicked

```python
def imageClicked(event)
```

image clicked event.
if the CTRL key is pressed, it will add a marker
else it will center the image on the clicked point

<a id="brighteyes_mcs.gui.main_window.MainWindow.drawMarkers"></a>

#### drawMarkers

```python
def drawMarkers()
```

draw the markers on the image

<a id="brighteyes_mcs.gui.main_window.MainWindow.fingerprintClicked"></a>

#### fingerprintClicked

```python
def fingerprintClicked(event)
```

fingerprint clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.update_fingerprint_mask"></a>

#### update\_fingerprint\_mask

```python
def update_fingerprint_mask()
```

update the fingerprint mask

<a id="brighteyes_mcs.gui.main_window.MainWindow.radio_ttm_local"></a>

#### radio\_ttm\_local

```python
@Slot()
def radio_ttm_local()
```

activate or disactivate the checkbox TTM in local mode

<a id="brighteyes_mcs.gui.main_window.MainWindow.radio_ttm_remote"></a>

#### radio\_ttm\_remote

```python
@Slot()
def radio_ttm_remote()
```

activate or disactivate the checkbox TTM in remote mode

<a id="brighteyes_mcs.gui.main_window.MainWindow.selectedAutoscaleImg"></a>

#### selectedAutoscaleImg

```python
@Slot()
def selectedAutoscaleImg()
```

Slot for the autoscale image checkbox

<a id="brighteyes_mcs.gui.main_window.MainWindow.selectedAutoscaleFingerprint"></a>

#### selectedAutoscaleFingerprint

```python
@Slot()
def selectedAutoscaleFingerprint()
```

Slot for the autoscale fingerprint checkbox

<a id="brighteyes_mcs.gui.main_window.MainWindow.microimageType"></a>

#### microimageType

```python
@Slot()
def microimageType(num)
```

Slot for the microimage type selection

<a id="brighteyes_mcs.gui.main_window.MainWindow.updateTables"></a>

#### updateTables

```python
@Slot()
def updateTables()
```

Update the Status tables

<a id="brighteyes_mcs.gui.main_window.MainWindow.test1"></a>

#### test1

```python
@Slot()
def test1()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test2"></a>

#### test2

```python
@Slot()
def test2()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test3"></a>

#### test3

```python
@Slot()
def test3()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test4"></a>

#### test4

```python
@Slot()
def test4()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test5"></a>

#### test5

```python
@Slot()
def test5()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test6"></a>

#### test6

```python
@Slot()
def test6()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test7"></a>

#### test7

```python
@Slot()
def test7()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.test8"></a>

#### test8

```python
@Slot()
def test8()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.define_circular"></a>

#### define\_circular

```python
def define_circular(circular_points)
```

define the points for the circular scan

<a id="brighteyes_mcs.gui.main_window.MainWindow.test9"></a>

#### test9

```python
@Slot()
def test9()
```

dummy button clicked event for test

<a id="brighteyes_mcs.gui.main_window.MainWindow.circularMotionActivateChanged"></a>

#### circularMotionActivateChanged

```python
@Slot()
def circularMotionActivateChanged()
```

activate or disactivate the circular motion

<a id="brighteyes_mcs.gui.main_window.MainWindow.load_circular"></a>

#### load\_circular

```python
def load_circular(ARRAY_SIZE=32)
```

load the circular scan position to the FPGA registers

<a id="brighteyes_mcs.gui.main_window.MainWindow.addcurrentconfmacro"></a>

#### addcurrentconfmacro

```python
@Slot()
def addcurrentconfmacro()
```

Slot for the add current configuration to the table for macros

<a id="brighteyes_mcs.gui.main_window.MainWindow.addcurrentconfmacrofcs"></a>

#### addcurrentconfmacrofcs

```python
@Slot()
def addcurrentconfmacrofcs()
```

Slot for the add current configuration to the table for macros
activating FCS preview and forcing to zero the range

<a id="brighteyes_mcs.gui.main_window.MainWindow.copyPositionsMarkers"></a>

#### copyPositionsMarkers

```python
@Slot()
def copyPositionsMarkers()
```

copy the markers to the table for macros

<a id="brighteyes_mcs.gui.main_window.MainWindow.copyPositionsMarkersFCS"></a>

#### copyPositionsMarkersFCS

```python
@Slot()
def copyPositionsMarkersFCS()
```

copy the markers to the table for macros
activating FCS preview and forcing to zero the range

<a id="brighteyes_mcs.gui.main_window.MainWindow.startBatchFCS"></a>

#### startBatchFCS

```python
@Slot()
def startBatchFCS()
```

start the batch event

<a id="brighteyes_mcs.gui.main_window.MainWindow.batchFCS"></a>

#### batchFCS

```python
@Slot()
def batchFCS()
```

the actual loop for the batch event

<a id="brighteyes_mcs.gui.main_window.MainWindow.stopBatchFCS"></a>

#### stopBatchFCS

```python
@Slot()
def stopBatchFCS()
```

stop the batch event

<a id="brighteyes_mcs.gui.main_window.MainWindow.timerConfigurationViewer_tick"></a>

#### timerConfigurationViewer\_tick

```python
@Slot()
def timerConfigurationViewer_tick()
```

timer tick event for the configuration viewer
it set the status bar with the CPU and RAM usage

<a id="brighteyes_mcs.gui.main_window.MainWindow.markersViewTable"></a>

#### markersViewTable

```python
@Slot()
def markersViewTable()
```

update the markers table

<a id="brighteyes_mcs.gui.main_window.MainWindow.timerPreviewImg_tick"></a>

#### timerPreviewImg\_tick

```python
@Slot()
def timerPreviewImg_tick()
```

timer tick event for the preview image
continuosly update the preview image

<a id="brighteyes_mcs.gui.main_window.MainWindow.draw_fingerprint"></a>

#### draw\_fingerprint

```python
def draw_fingerprint(data_finger_print, saturation_data)
```



<a id="brighteyes_mcs.gui.main_window.MainWindow.openConsoleWidget"></a>

#### openConsoleWidget

```python
def openConsoleWidget()
```

open the console widget

<a id="brighteyes_mcs.gui.main_window.MainWindow.microimage_analysis"></a>

#### microimage\_analysis

```python
def microimage_analysis(data_finger_print)
```

microimage analysis in live, useful for alligment

<a id="brighteyes_mcs.gui.main_window.MainWindow.temporalSettingsChanged"></a>

#### temporalSettingsChanged

```python
@Slot()
def temporalSettingsChanged()
```



<a id="brighteyes_mcs.gui.main_window.MainWindow.checkBoxLockRatioChanged"></a>

#### checkBoxLockRatioChanged

```python
@Slot()
def checkBoxLockRatioChanged()
```

lock the ratio of the ROI

<a id="brighteyes_mcs.gui.main_window.MainWindow.loadPreset"></a>

#### loadPreset

```python
@Slot()
def loadPreset()
```

load the preset configuration

<a id="brighteyes_mcs.gui.main_window.MainWindow.savePreset"></a>

#### savePreset

```python
@Slot()
def savePreset()
```

save the preset configuration

<a id="brighteyes_mcs.gui.main_window.MainWindow.calibrationFactorChanged"></a>

#### calibrationFactorChanged

```python
@Slot()
def calibrationFactorChanged()
```

calibration factor changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.offset_V_Changed"></a>

#### offset\_V\_Changed

```python
@Slot()
def offset_V_Changed()
```

offset in Volts changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.offset_um_Changed"></a>

#### offset\_um\_Changed

```python
@Slot()
def offset_um_Changed(force=False)
```

offset in um changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.updatePixelValueChanged"></a>

#### updatePixelValueChanged

```python
@Slot()
def updatePixelValueChanged(number=None)
```

update the number of pixel, line, frame changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.rangeValueChanged"></a>

#### rangeValueChanged

```python
@Slot()
def rangeValueChanged(number=None)
```

the range in um is changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.offset_um_update"></a>

#### offset\_um\_update

```python
@Slot()
def offset_um_update(force=False)
```

called when the offset in um is changed

<a id="brighteyes_mcs.gui.main_window.MainWindow.spatialSettingsChanged"></a>

#### spatialSettingsChanged

```python
@Slot()
def spatialSettingsChanged(force=False)
```

spatial settings changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.positionSettingsChanged"></a>

#### positionSettingsChanged

```python
@Slot()
def positionSettingsChanged(force=False)
```

position settings changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.positionSettingsChanged_apply"></a>

#### positionSettingsChanged\_apply

```python
def positionSettingsChanged_apply(force=False)
```

actuation of the position settings changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.DFD_clicked"></a>

#### DFD\_clicked

```python
@Slot()
def DFD_clicked()
```

activate the DFD mode

<a id="brighteyes_mcs.gui.main_window.MainWindow.updateMaxMinVoltages"></a>

#### updateMaxMinVoltages

```python
@Slot()
def updateMaxMinVoltages()
```

event when the max and min voltages are changed

<a id="brighteyes_mcs.gui.main_window.MainWindow.plotSettingsChanged"></a>

#### plotSettingsChanged

```python
@Slot()
def plotSettingsChanged()
```



<a id="brighteyes_mcs.gui.main_window.MainWindow.previewButtonClicked"></a>

#### previewButtonClicked

```python
@Slot()
def previewButtonClicked()
```

preview button clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.startButtonClicked"></a>

#### startButtonClicked

```python
@Slot()
def startButtonClicked()
```

start button clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.stopButtonClicked"></a>

#### stopButtonClicked

```python
@Slot()
def stopButtonClicked()
```

stop button clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.startAcquisition"></a>

#### startAcquisition

```python
def startAcquisition(activate_preview=False, do_run=True)
```

the actual start acquisition function

<a id="brighteyes_mcs.gui.main_window.MainWindow.test_analog_digital"></a>

#### test\_analog\_digital

```python
@Slot()
def test_analog_digital()
```

experimental mixed analog and digital mode

<a id="brighteyes_mcs.gui.main_window.MainWindow.trace_parameters_changed"></a>

#### trace\_parameters\_changed

```python
@Slot()
def trace_parameters_changed()
```

trace parameters changed event

<a id="brighteyes_mcs.gui.main_window.MainWindow.configure_analog"></a>

#### configure\_analog

```python
def configure_analog()
```

configure the dictionary for the analog input

<a id="brighteyes_mcs.gui.main_window.MainWindow.activateShowPreview"></a>

#### activateShowPreview

```python
def activateShowPreview(enable)
```

activate the preview mode

<a id="brighteyes_mcs.gui.main_window.MainWindow.activateFIFOflag"></a>

#### activateFIFOflag

```python
def activateFIFOflag()
```

activate the FIFO flag

<a id="brighteyes_mcs.gui.main_window.MainWindow.grabPanorama"></a>

#### grabPanorama

```python
@Slot()
def grabPanorama()
```

grab the panorama image

<a id="brighteyes_mcs.gui.main_window.MainWindow.updatePreviewConfiguration"></a>

#### updatePreviewConfiguration

```python
def updatePreviewConfiguration()
```

update the preview configuration - channel selection

<a id="brighteyes_mcs.gui.main_window.MainWindow.defineFilename"></a>

#### defineFilename

```python
def defineFilename(with_folder=True)
```

helper for define the filename of the data output

<a id="brighteyes_mcs.gui.main_window.MainWindow.start"></a>

#### start

```python
@Slot()
def start()
```

start the acquisition

<a id="brighteyes_mcs.gui.main_window.MainWindow.ttm_activate_change_state"></a>

#### ttm\_activate\_change\_state

```python
@Slot()
def ttm_activate_change_state()
```

activate or deactivate the TTM

<a id="brighteyes_mcs.gui.main_window.MainWindow.ttm_remote_is_up"></a>

#### ttm\_remote\_is\_up

```python
def ttm_remote_is_up()
```

check if the TTM is up

<a id="brighteyes_mcs.gui.main_window.MainWindow.checkAlerts"></a>

#### checkAlerts

```python
@Slot()
def checkAlerts()
```

check the GUI alerts i.e. potential wrong parameters

<a id="brighteyes_mcs.gui.main_window.MainWindow.previewLoop"></a>

#### previewLoop

```python
def previewLoop()
```

the actual preview loop

<a id="brighteyes_mcs.gui.main_window.MainWindow.finalizeAcquisition"></a>

#### finalizeAcquisition

```python
def finalizeAcquisition()
```

finalize the acquisition: save the data, add metadata, etc.

<a id="brighteyes_mcs.gui.main_window.MainWindow.cmd_filename_ttm"></a>

#### cmd\_filename\_ttm

```python
@Slot()
def cmd_filename_ttm()
```

call the dialog for setting the filename for the TTM data receiver

<a id="brighteyes_mcs.gui.main_window.MainWindow.analog_before_stop"></a>

#### analog\_before\_stop

```python
def analog_before_stop()
```

set the analog output to 0V before stopping the acquisition

<a id="brighteyes_mcs.gui.main_window.MainWindow.stopAcquisition"></a>

#### stopAcquisition

```python
def stopAcquisition()
```

stop the acquisition

<a id="brighteyes_mcs.gui.main_window.MainWindow.stop"></a>

#### stop

```python
@Slot()
def stop()
```

stop the acquisition clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.sendCmdRun"></a>

#### sendCmdRun

```python
def sendCmdRun()
```

send the run command to the FPGA

<a id="brighteyes_mcs.gui.main_window.MainWindow.sendCmdStop"></a>

#### sendCmdStop

```python
def sendCmdStop()
```

send the stop command to the FPGA

<a id="brighteyes_mcs.gui.main_window.MainWindow.getPreviewImage"></a>

#### getPreviewImage

```python
def getPreviewImage(projection="xy", rgb=False)
```

get the preview image

<a id="brighteyes_mcs.gui.main_window.MainWindow.getPreviewFlatData"></a>

#### getPreviewFlatData

```python
def getPreviewFlatData()
```

get the preview flat data

<a id="brighteyes_mcs.gui.main_window.MainWindow.getCurrentPreviewImage"></a>

#### getCurrentPreviewImage

```python
def getCurrentPreviewImage(preview_img=None)
```

get the current preview image

<a id="brighteyes_mcs.gui.main_window.MainWindow.plotPreviewImage"></a>

#### plotPreviewImage

```python
def plotPreviewImage(img=None)
```

plot the preview image

<a id="brighteyes_mcs.gui.main_window.MainWindow.plotCurrentImage"></a>

#### plotCurrentImage

```python
def plotCurrentImage()
```

plot the current image

<a id="brighteyes_mcs.gui.main_window.MainWindow.selectChannelSum"></a>

#### selectChannelSum

```python
@Slot()
def selectChannelSum()
```

select the sum channel

<a id="brighteyes_mcs.gui.main_window.MainWindow.SaveConfigurationCmd"></a>

#### SaveConfigurationCmd

```python
@Slot()
def SaveConfigurationCmd()
```

save the configuration clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.SaveConfiguration"></a>

#### SaveConfiguration

```python
@Slot()
def SaveConfiguration()
```

save the configuration to a .cfg file

<a id="brighteyes_mcs.gui.main_window.MainWindow.LoadConfigurationCmd"></a>

#### LoadConfigurationCmd

```python
@Slot()
def LoadConfigurationCmd()
```

load the configuration clicked event

<a id="brighteyes_mcs.gui.main_window.MainWindow.LoadConfiguration"></a>

#### LoadConfiguration

```python
@Slot()
def LoadConfiguration(filecfg="")
```

load the configuration from a .cfg file

<a id="brighteyes_mcs.gui.main_window.MainWindow.script_plot_fingerprint"></a>

#### script\_plot\_fingerprint

```python
def script_plot_fingerprint(fingerprint)
```

plot the fingerprint, handle for scripts

<a id="brighteyes_mcs.gui.main_window.MainWindow.script_plot_shiftvector"></a>

#### script\_plot\_shiftvector

```python
def script_plot_shiftvector(sv=None)
```

plot the shift vector, handle for scripts

<a id="brighteyes_mcs.gui.main_window.NumpyEncoder"></a>

## NumpyEncoder Objects

```python
class NumpyEncoder(json.JSONEncoder)
```

helper class for encoding numpy arrays to json

<a id="brighteyes_mcs.gui.main_window_design"></a>

# brighteyes\_mcs.gui.main\_window\_design

<a id="brighteyes_mcs.gui.scispinbox"></a>

# brighteyes\_mcs.gui.scispinbox

Author: Luca Bega. Istituto Italiano di Tecnologia

<a id="brighteyes_mcs.gui.ttm_widget"></a>

# brighteyes\_mcs.gui.ttm\_widget

<a id="brighteyes_mcs.gui.ttm_widget_design"></a>

# brighteyes\_mcs.gui.ttm\_widget\_design

<a id="brighteyes_mcs.gui.ttm_widget_test"></a>

# brighteyes\_mcs.gui.ttm\_widget\_test

<a id="brighteyes_mcs.gui"></a>

# brighteyes\_mcs.gui

<a id="brighteyes_mcs.libs.cython"></a>

# brighteyes\_mcs.libs.cython

<a id="brighteyes_mcs.libs.fpga_handle"></a>

# brighteyes\_mcs.libs.fpga\_handle

<a id="brighteyes_mcs.libs.h5manager"></a>

# brighteyes\_mcs.libs.h5manager

<a id="brighteyes_mcs.libs.mp_shared_array"></a>

# brighteyes\_mcs.libs.mp\_shared\_array

<a id="brighteyes_mcs.libs.mp_shared_array.MemorySharedNumpyArray"></a>

## MemorySharedNumpyArray Objects

```python
class MemorySharedNumpyArray(object)
```

A shared array (based on multiprocessing Array). Also, you can get a Numpy handle
to the shared array with the get_numpy_handle() method. If you need the locking etc.
capabilities of the mp.Array, you can access the data attribute directly.

**Attributes**:

- `data` _mp.Array_ - the shared array
- `sampling` - information about the physical spacing between elements
  (e.g. pixel size). The information will be the same for all array
  views. Make sure that when slicing, the dimensionality is appropriate.
- `id` _str_ - a unique identifier (tag) for an array instance. Makes dealing with
  array views a little bit more straightforward
- `np_shape` _tuple_ - the shape of the array
- `size` _int_ - the size of the flattened array
- `np.dtype` _str_ - the Numpy dtype string

<a id="brighteyes_mcs.libs.mp_shared_array.MemorySharedNumpyArray.__init__"></a>

#### \_\_init\_\_

```python
def __init__(dtype, shape, sampling=0, lock=True)
```

**Arguments**:

- `dtype` _str_ - a Numpy data type string ('uint32' etc.). You can also use the
  constants defined in Numpy (np.uint32 etc.)
- `shape` _tuple_ - the shape of the array (e.g. (20, 50, 200))
- `sampling` - sampling info, e.g. tuple of pixel spacings in an image
  

**Arguments**:

- `lock` - Apply a process lock.

<a id="brighteyes_mcs.libs.mp_shared_array.MemorySharedNumpyArray.get_numpy_handle"></a>

#### get\_numpy\_handle

```python
def get_numpy_handle(reshape=True)
```

Return a Numpy array handle to the shared array.

**Returns**:

- `np.ndarray` - the array reshaped to the original shape definition

<a id="brighteyes_mcs.libs.multithread_caller_helper"></a>

# brighteyes\_mcs.libs.multithread\_caller\_helper

<a id="brighteyes_mcs.libs.multithread_caller_helper.Worker"></a>

## Worker Objects

```python
class Worker(QRunnable)
```

Worker thread

Inherits from QRunnable to handler worker thread setup, signals and wrap-up.

**Arguments**:

- `callback` (`function`): The function callback to run on this worker thread. Supplied args and
kwargs will be passed through to the runner.
- `args`: Arguments to pass to the callback function
- `kwargs`: Keywords to pass to the callback function

<a id="brighteyes_mcs.libs.multithread_caller_helper.Worker.run"></a>

#### run

```python
@Slot()
def run()
```

Initialise the runner function with passed args, kwargs.

<a id="brighteyes_mcs.libs.plugin_loader"></a>

# brighteyes\_mcs.libs.plugin\_loader

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager"></a>

## PluginsManager Objects

```python
class PluginsManager()
```

Manages the plugins for the main window application.

**Attributes**:

- `main_window` _QMainWindow_ - The main window of the application.
- `plugin_instances` _dict_ - Dictionary to store plugin instances.
- `trigger_register` _dict_ - Dictionary to store registered triggers.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.__init__"></a>

#### \_\_init\_\_

```python
def __init__(main_window)
```

Initialize the PluginsManager.

**Arguments**:

- `main_window` _QMainWindow_ - The main window of the application.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.signal_emitted"></a>

#### signal\_emitted

```python
@Slot()
def signal_emitted(string)
```

Slot to handle emitted signals.

**Arguments**:

- `string` _str_ - The emitted signal string.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.plugin_list"></a>

#### plugin\_list

```python
def plugin_list()
```

Get the list of available plugins.

**Returns**:

- `list` - List of available plugins.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.plugin_loader"></a>

#### plugin\_loader

```python
def plugin_loader(plugin_name)
```

Load a plugin by name.

**Arguments**:

- `plugin_name` _str_ - The name of the plugin to load.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.instances"></a>

#### instances

```python
def instances()
```

Get the instances of loaded plugins.

**Returns**:

- `dict` - Dictionary of plugin instances.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.addTab"></a>

#### addTab

```python
def addTab(widget, caption)
```

Add a tab to the main window.

**Arguments**:

- `widget` _QWidget_ - The widget to add as a tab.
- `caption` _str_ - The caption for the tab.

<a id="brighteyes_mcs.libs.plugin_loader.PluginsManager.register_trigger"></a>

#### register\_trigger

```python
def register_trigger(trigger_name, func)
```

Register a trigger with a function.

**Arguments**:

- `trigger_name` _str_ - The name of the trigger.
- `func` _callable_ - The function to call when the trigger is emitted.

<a id="brighteyes_mcs.libs.print_dec"></a>

# brighteyes\_mcs.libs.print\_dec

<a id="brighteyes_mcs.libs.print_dec.print_dec"></a>

#### print\_dec

```python
def print_dec(*objects, sep=" ", end="\n", file=sys.stdout, flush=False)
```

A print "decorated": it add information about line and the file in which this command is called

<a id="brighteyes_mcs.libs.processes.acquisition_loop_process"></a>

# brighteyes\_mcs.libs.processes.acquisition\_loop\_process

<a id="brighteyes_mcs.libs.processes.data_pre_process"></a>

# brighteyes\_mcs.libs.processes.data\_pre\_process

<a id="brighteyes_mcs.libs.processes.data_pre_process.DataPreProcess"></a>

## DataPreProcess Objects

```python
class DataPreProcess(mp.Process)
```

<a id="brighteyes_mcs.libs.processes.data_pre_process.DataPreProcess.__init__"></a>

#### \_\_init\_\_

```python
def __init__(queue_in,
             dict_of_shared_loc,
             last_preprocessed_len,
             dict_of_queue_array_out,
             dict_of_dtype_queue_array_out,
             len_buffer=0,
             debug=False,
             use_rust_fifo=True)
```

**Arguments**:

- `queue_in`: this is the queue from the fpgahandleprocess each elements contains ["FIFONAME", data]
- `dict_of_shared_loc`: {'FIFONAME':shared_loc_fifo,...}
- `dict_of_queue_array_out`: {'FIFONAME':shared_queue_array_out,...}
- `dict_of_dtype_queue_array_out`: {'FIFONAME':dtype_shared_queue_array_out,...}

<a id="brighteyes_mcs.libs.processes.fpga_handle_process_fifo_new"></a>

# brighteyes\_mcs.libs.processes.fpga\_handle\_process\_fifo\_new

<a id="brighteyes_mcs.libs.processes"></a>

# brighteyes\_mcs.libs.processes

<a id="brighteyes_mcs.libs.restapi"></a>

# brighteyes\_mcs.libs.restapi

<a id="brighteyes_mcs.libs.restapi.NumpyEncoder"></a>

## NumpyEncoder Objects

```python
class NumpyEncoder(json.JSONEncoder)
```

Custom JSON encoder for NumPy arrays

<a id="brighteyes_mcs.libs.restapi.FastAPIServerThread"></a>

## FastAPIServerThread Objects

```python
class FastAPIServerThread(threading.Thread)
```

Thread class for running the FastAPI server

<a id="brighteyes_mcs.libs.restapi.FastAPIServerThread.__init__"></a>

#### \_\_init\_\_

```python
def __init__(main_window, host="127.0.0.1", port=8000)
```

Constructor for the FastAPIServerThread class that initializes the FastAPI app and the server configuration parameters (host and port)

<a id="brighteyes_mcs.libs.restapi.FastAPIServerThread.run"></a>

#### run

```python
def run()
```

Method to run the FastAPI server

<a id="brighteyes_mcs.libs.restapi.FastAPIServerThread.stop"></a>

#### stop

```python
def stop()
```

Method to stop the FastAPI server

<a id="brighteyes_mcs.libs.rust_fifo_reader"></a>

# brighteyes\_mcs.libs.rust\_fifo\_reader

<a id="brighteyes_mcs.libs.spad_fcs_manager"></a>

# brighteyes\_mcs.libs.spad\_fcs\_manager

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager"></a>

## SpadFcsManager Objects

```python
class SpadFcsManager(QObject)
```

Manages the SPAD FCS (Single-Photon Avalanche Diode Fluorescence Correlation Spectroscopy) operations, including FPGA connections, data acquisition, and processing.

**Attributes**:

- `channels` _int_ - Number of channels.
- `dim_detector` _int_ - Dimension of the detector.
- `niAddr` _str_ - NI address.
- `bitfile` _str_ - Path to the bitfile.
- `timeout_fifos` _float_ - Timeout for the FIFOs.
- `fpga_handle` _FpgaHandle_ - Handle for the FPGA.
- `shared_arrays_ready` _bool_ - Flag indicating if shared arrays are ready.
- `mp_manager` _multiprocessing.Manager_ - Manager for multiprocessing.
- `ultra_dict_inst` _dict_ - Dictionary for ultra configuration.
- `shared_dict` _dict_ - Shared dictionary for multiprocessing.
- `default_configuration` _dict_ - Default configuration for the registers.
- `requested_depth` _int_ - Requested depth for acquisition.
- `actual_depth` _int_ - Actual depth for acquisition.
- `timebins_per_pixel` _int_ - Number of time bins per pixel.
- `time_resolution` _float_ - Time resolution.
- `dim_x` _int_ - Number of pixels in x dimension.
- `dim_y` _int_ - Number of pixels in y dimension.
- `dim_z` _int_ - Number of frames.
- `dim_rep` _int_ - Number of repetitions.
- `previewProcess` _AcquisitionLoopProcess_ - Process for previewing data.
- `expected_raw_data` _int_ - Expected raw data.
- `expected_raw_data_per_frame` _int_ - Expected raw data per frame.
- `registers_configuration` _dict_ - Configuration of the registers.
- `shared_memory_buffer` _MemorySharedNumpyArray_ - Shared memory buffer.
- `shared_image_xy` _MemorySharedNumpyArray_ - Shared image in xy plane.
- `shared_fingerprint` _MemorySharedNumpyArray_ - Shared fingerprint data.
- `shared_fingerprint_mask` _MemorySharedNumpyArray_ - Shared fingerprint mask.
- `is_connected` _bool_ - Flag indicating if connected to FPGA.
- `fifo_chuck_size` _int_ - Size of the FIFO chuck.
- `acquisition_done_event` _multiprocessing.Event_ - Event for acquisition done.
- `acquisition_almost_done_event` _multiprocessing.Event_ - Event for acquisition almost done.
- `acquisition_run_event` _multiprocessing.Event_ - Event for acquisition run.
- `acquisition_stop_event` _multiprocessing.Event_ - Event for acquisition stop.
- `activate_preview_event` _multiprocessing.Event_ - Event for activating preview.
- `autocorrelation_maxx` _int_ - Maximum value for autocorrelation.
- `trace_bins` _int_ - Number of trace bins.
- `trace_sample_per_bins` _int_ - Number of samples per trace bin.
- `preview_buffer_size_in_words` _int_ - Size of the preview buffer in words.
- `len_fifo_prebuffer` _int_ - Length of the FIFO prebuffer.
- `activated_fifos_list` _list_ - List of activated FIFOs.
- `DFD_Activate` _bool_ - Flag for DFD activation.
- `snake_walk` _bool_ - Flag for snake walk mode.
- `use_rust_fifo` _bool_ - Flag for using Rust FIFO.
- `debug` _bool_ - Debug flag.

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.__init__"></a>

#### \_\_init\_\_

```python
def __init__(filename="bitfiles/MyBitfileUSB.lvbitx",
             address="RIO0",
             channels=25)
```

Constructor of the class of SpaFCSManager

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.__del__"></a>

#### \_\_del\_\_

```python
def __del__()
```

Destructor of the class

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_channels"></a>

#### set\_channels

```python
def set_channels(ch)
```

Set the number of channels

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.activateShowPreview"></a>

#### activateShowPreview

```python
def activateShowPreview(enable)
```

Activate the preview flag

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.setActivatedFifo"></a>

#### setActivatedFifo

```python
def setActivatedFifo(fifos_list)
```

Set the activated FIFOs

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_stop"></a>

#### acquisition\_stop

```python
def acquisition_stop()
```

Stop the acquisition

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_run"></a>

#### acquisition\_run

```python
def acquisition_run()
```

Run the acquisition

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_done_reset"></a>

#### acquisition\_done\_reset

```python
def acquisition_done_reset()
```

Reset the acquisition done event

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_almost_done_reset"></a>

#### acquisition\_almost\_done\_reset

```python
def acquisition_almost_done_reset()
```

Reset the acquisition almost done event

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_is_done"></a>

#### acquisition\_is\_done

```python
def acquisition_is_done()
```

Check if the acquisition is done

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.acquisition_is_almost_done"></a>

#### acquisition\_is\_almost\_done

```python
def acquisition_is_almost_done()
```

Check if the acquisition is almost done

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_activate_preview"></a>

#### set\_activate\_preview

```python
def set_activate_preview(active=True)
```

Activate the preview

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_activate_DFD"></a>

#### set\_activate\_DFD

```python
def set_activate_DFD(activate=True)
```

Activate the DFD mode

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_activate_snake_walk"></a>

#### set\_activate\_snake\_walk

```python
def set_activate_snake_walk(activate=True)
```

Set the snake walk (bidirectional scanning)

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_bit_file"></a>

#### set\_bit\_file

```python
def set_bit_file(bitfile="")
```

Set the bit file for the 1st FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_ni_addr"></a>

#### set\_ni\_addr

```python
def set_ni_addr(niAddr="")
```

Set the NI address for the 1st FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_bit_file_second_fpga"></a>

#### set\_bit\_file\_second\_fpga

```python
def set_bit_file_second_fpga(bitfile="")
```

Set the bit file for the 2nd FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_ni_addr_second_fpga"></a>

#### set\_ni\_addr\_second\_fpga

```python
def set_ni_addr_second_fpga(niAddr="")
```

Set the NI address for the 2nd FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_preview_buffer_size_in_words"></a>

#### set\_preview\_buffer\_size\_in\_words

```python
def set_preview_buffer_size_in_words(preview_buffer_size_in_words)
```

Set the preview buffer size in words

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_len_fifo_prebuffer"></a>

#### set\_len\_fifo\_prebuffer

```python
def set_len_fifo_prebuffer(len_fifo_prebuffer)
```

Set the length of the FIFO prebuffer

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_timeout_fifos"></a>

#### set\_timeout\_fifos

```python
def set_timeout_fifos(timeout)
```

Set the timeout for the FIFOs

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.connect"></a>

#### connect

```python
def connect(initial_registers={}, list_fifos=[])
```

Connect to the FPGA using FPGA handle class

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_filename_h5"></a>

#### set\_filename\_h5

```python
def set_filename_h5(filename)
```

Set the filename for the HDF5 file

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_fingerprint_mask"></a>

#### set\_fingerprint\_mask

```python
def set_fingerprint_mask(fingerprint_mask)
```

Set the fingerprint mask

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_use_rust_fifo"></a>

#### set\_use\_rust\_fifo

```python
def set_use_rust_fifo(value=True)
```

Set the use of rust FIFO

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.run"></a>

#### run

```python
def run()
```

Run the FPGA, start the data process, the preview process and run the FPGA handle class

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.previewProcess_isAlive"></a>

#### previewProcess\_isAlive

```python
def previewProcess_isAlive()
```

Preview process is alive

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.dataProcess_isAlive"></a>

#### dataProcess\_isAlive

```python
def dataProcess_isAlive()
```

dataProcess is alive

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.freeMemory"></a>

#### freeMemory

```python
def freeMemory()
```

Free the memory

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.setRegistersDict"></a>

#### setRegistersDict

```python
def setRegistersDict(myconf)
```

Set the registers dictionary

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.readRegistersDict"></a>

#### readRegistersDict

```python
def readRegistersDict()
```

Read the registers dictionary

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.update_chuck"></a>

#### update\_chuck

```python
def update_chuck()
```

Update the chuck size

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getCurrentPreviewElement"></a>

#### getCurrentPreviewElement

```python
def getCurrentPreviewElement(fifo_name="FIFO")
```

Get the current preview element

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getCurrentAcquistionElement"></a>

#### getCurrentAcquistionElement

```python
def getCurrentAcquistionElement(fifo_name="FIFO")
```

Get the current acquisition element

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getLastPreprocessedLen"></a>

#### getLastPreprocessedLen

```python
def getLastPreprocessedLen(fifo_name="FIFO")
```

Get the last preprocessed length

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getExpectedFifoElements"></a>

#### getExpectedFifoElements

```python
def getExpectedFifoElements()
```

Get the expected FIFO elements

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getExpectedFifoElementsPerFrame"></a>

#### getExpectedFifoElementsPerFrame

```python
def getExpectedFifoElementsPerFrame()
```

Get the expected FIFO elements per frame

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.stopFPGA"></a>

#### stopFPGA

```python
def stopFPGA()
```

stop the FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.stopAcquisition"></a>

#### stopAcquisition

```python
def stopAcquisition()
```

Stop the acquisition

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.stopPreview"></a>

#### stopPreview

```python
def stopPreview()
```

Stop the preview

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_current_z"></a>

#### get\_current\_z

```python
def get_current_z()
```

Get the current z

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_current_rep"></a>

#### get\_current\_rep

```python
def get_current_rep()
```

Get the current repetition

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_total_photon"></a>

#### get\_total\_photon

```python
def get_total_photon()
```

Get the number of total photon

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_number_of_threads_h5"></a>

#### get\_number\_of\_threads\_h5

```python
def get_number_of_threads_h5()
```

Get the number of threads

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.reset"></a>

#### reset

```python
def reset()
```

Reset the FPGA

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getFingerprint"></a>

#### getFingerprint

```python
def getFingerprint()
```

Get the fingerprint

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getFingerprintCumulative"></a>

#### getFingerprintCumulative

```python
def getFingerprintCumulative()
```

Get the fingerprint cumulative

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getFingerprintCumulativeLast10000"></a>

#### getFingerprintCumulativeLast10000

```python
def getFingerprintCumulativeLast10000()
```

Get the fingerprint cumulative last 10000 data packets

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getFingerprintCumulativeLastFrame"></a>

#### getFingerprintCumulativeLastFrame

```python
def getFingerprintCumulativeLastFrame()
```

Get the fingerprint cumulative last frame

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getFingerprintSaturation"></a>

#### getFingerprintSaturation

```python
def getFingerprintSaturation()
```

Get the fingerprint saturation

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getImage"></a>

#### getImage

```python
def getImage()
```

Get the image

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.setSelectedChannel"></a>

#### setSelectedChannel

```python
def setSelectedChannel(ch)
```

Set the selected channel

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_autocorrelation_maxx"></a>

#### set\_autocorrelation\_maxx

```python
def set_autocorrelation_maxx(value=20)
```

Set the autocorrelation maxx

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_trace_bins"></a>

#### set\_trace\_bins

```python
def set_trace_bins(trace_bins=30000)
```

Set the trace bins

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.set_trace_sample_per_bins"></a>

#### set\_trace\_sample\_per\_bins

```python
def set_trace_sample_per_bins(trace_sample_per_bins=10000)
```

Set the trace sample per bins

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getAutocorrelation"></a>

#### getAutocorrelation

```python
def getAutocorrelation()
```

Get the autocorrelation

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getTrace"></a>

#### getTrace

```python
def getTrace()
```

Get the trace

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getPreviewImage"></a>

#### getPreviewImage

```python
def getPreviewImage(projection="xy", rgb=False)
```

Get the preview image with at selected projection

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.getPreviewFlatData"></a>

#### getPreviewFlatData

```python
def getPreviewFlatData(frame=0, channel=10)
```

Get the preview flat data

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_registers_configuration"></a>

#### get\_registers\_configuration

```python
def get_registers_configuration()
```

Get the registers configuration

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.update_shared_dict"></a>

#### update\_shared\_dict

```python
def update_shared_dict(ndict={})
```

Update the shared dictionary

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.read_shared_dict"></a>

#### read\_shared\_dict

```python
def read_shared_dict()
```

Read the shared dictionary

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.get_FIFO_status"></a>

#### get\_FIFO\_status

```python
def get_FIFO_status()
```

Get the status of the FIFO

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.trace_reset"></a>

#### trace\_reset

```python
def trace_reset()
```

Reset the trace process

<a id="brighteyes_mcs.libs.spad_fcs_manager.SpadFcsManager.FCS_reset"></a>

#### FCS\_reset

```python
def FCS_reset()
```

Reset the FCS process

<a id="brighteyes_mcs.libs.table_manager"></a>

# brighteyes\_mcs.libs.table\_manager

<a id="brighteyes_mcs.libs.ttm"></a>

# brighteyes\_mcs.libs.ttm

<a id="brighteyes_mcs.libs"></a>

# brighteyes\_mcs.libs

<a id="brighteyes_mcs.plugins.ao_system.cobolt_ctl"></a>

# brighteyes\_mcs.plugins.ao\_system.cobolt\_ctl

<a id="brighteyes_mcs.plugins.ao_system.load_plugin"></a>

# brighteyes\_mcs.plugins.ao\_system.load\_plugin

The load_plugin.py is the default loader of the plugin that can be modified in order to implement the plugin.
Remind to add from .load_plugin import load_plugin in the __init__.py

<a id="brighteyes_mcs.plugins.ao_system"></a>

# brighteyes\_mcs.plugins.ao\_system

<a id="brighteyes_mcs.plugins.myplugin.gui.plugin_gui"></a>

# brighteyes\_mcs.plugins.myplugin.gui.plugin\_gui

<a id="brighteyes_mcs.plugins.myplugin.load_plugin"></a>

# brighteyes\_mcs.plugins.myplugin.load\_plugin

The load_plugin.py is the default loader of the plugin that can be modified in order to implement the plugin.
Remind to add from .load_plugin import load_plugin in the __init__.py
The parameter plugin_manager allows to QWidget to the plugins
plugin_manager.addTab(context["widget"], "myplugin")

<a id="brighteyes_mcs.plugins.myplugin.plugin_form"></a>

# brighteyes\_mcs.plugins.myplugin.plugin\_form

<a id="brighteyes_mcs.plugins.myplugin.plugin_form.myForm"></a>

## myForm Objects

```python
class myForm(Ui_Form)
```

An example of implementation of the QWidget used by the plugin

<a id="brighteyes_mcs.plugins.myplugin"></a>

# brighteyes\_mcs.plugins.myplugin

<a id="brighteyes_mcs.plugins.script_launcher.gui.plugin_gui"></a>

# brighteyes\_mcs.plugins.script\_launcher.gui.plugin\_gui

<a id="brighteyes_mcs.plugins.script_launcher.load_plugin"></a>

# brighteyes\_mcs.plugins.script\_launcher.load\_plugin

The load_plugin.py is the default loader of the plugin that can be modified in order to implement the plugin.
Remind to add from .load_plugin import load_plugin in the __init__.py
The parameter plugin_manager allows to QWidget to the plugins
plugin_manager.addTab(context["widget"], "myplugin")

<a id="brighteyes_mcs.plugins.script_launcher.plugin_form"></a>

# brighteyes\_mcs.plugins.script\_launcher.plugin\_form

An example of implementation of the QWidget used by the plugin
This script is can run also as stand-alone form.

<a id="brighteyes_mcs.plugins.script_launcher.plugin_form.myForm"></a>

## myForm Objects

```python
class myForm(Ui_Form, QWidget)
```

An example of implementation of the QWidget used by the plugin

<a id="brighteyes_mcs.plugins.script_launcher"></a>

# brighteyes\_mcs.plugins.script\_launcher

<a id="brighteyes_mcs.plugins"></a>

# brighteyes\_mcs.plugins

<a id="brighteyes_mcs.__main__"></a>

# brighteyes\_mcs.\_\_main\_\_

<a id="scripts"></a>

# scripts

<a id="scripts.ffs_analysis_script"></a>

# scripts.ffs\_analysis\_script

Script that can be launched directly on the ScriptLauncher.
Calculate and shows the FSC correlation of the last data acquired.

<a id="scripts.ffs_analysis_script.chunksize"></a>

#### chunksize

s

<a id="scripts.ffs_analysis_script.corRes"></a>

#### corRes

'resolution' of the correlation function: the higher this number, the more lag times are used

<a id="scripts.ffs_analysis_script.start"></a>

#### start

start index to fit the data, set to 15-30 to remove the afterpulse component at short lag times

<a id="scripts.ffs_analysis_script.fitarray"></a>

#### fitarray

parameters to fit

<a id="scripts.ffs_analysis_script.minBound"></a>

#### minBound

minimum values for the parameters

<a id="scripts.ffs_analysis_script.maxBound"></a>

#### maxBound

maximum values for the parameters

<a id="scripts.ffs_analysis_script.SF"></a>

#### SF

shape factor, i.e. z0/w0 with z0 the height of the PSF and w0 the width (1/e^2 radius of the intensity)

<a id="scripts.ffs_analysis_script.startValues"></a>

#### startValues

start values for the fit

<a id="scripts.ffs_analysis_script.plotInfo"></a>

#### plotInfo

used for the color of the output plot

<a id="scripts.ffs_analysis_script.startValues"></a>

#### startValues

start values for the fit

<a id="scripts.ffs_analysis_script.startValues"></a>

#### startValues

start values for the fit

<a id="scripts.ffs_analysis_script.w0"></a>

#### w0

from circFCS 2021-11-25

<a id="scripts.grid_calibration"></a>

# scripts.grid\_calibration

Script that can be launched directly on the ScriptLauncher.
This script can be used with by using a grid sample
It calculates the distances between the grid cell,
and it is useful to perform calculate the calibration factor
of the positioner (galvo mirror)

<a id="scripts.grid_calibration.calib_x"></a>

#### calib\_x

um/V

<a id="scripts.grid_calibration.calib_y"></a>

#### calib\_y

um/V

<a id="scripts.grid_calibration.calib_Vx"></a>

#### calib\_Vx

px/V

<a id="scripts.grid_calibration.calib_Vy"></a>

#### calib\_Vy

px/V

<a id="scripts.grid_calibration.pad_width"></a>

#### pad\_width

2000

<a id="scripts.grid_calibration.T"></a>

#### T

um

<a id="scripts.shift_vectors"></a>

# scripts.shift\_vectors

Script that can be launched directly on the ScriptLauncher.
This script calculate and shows the shift vector of the last ascquired image.

<a id="scripts.shift_vectors.dset"></a>

#### dset

np.squeeze(data)

