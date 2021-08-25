Here is an example of main for the LAAS Testbench data. It plots the voltage values on overlaid curves for several cycles in function of time.

```python
from dataset_testbench_pkg.Functions_TestbenchComputeData import *
from dataset_testbench_pkg.Functions_TestbenchPlotCurves import *
from utilities_pkg.Utilities_PlotCurves import *
from utilities_pkg import *
from dataset_testbench_pkg import *

file_title1 = 'dataset_testbench_files/20210803_Cycle50A_LiFePO4_BATCONNECT_bat1_CA1.txt'

dic_dataSet1, nbCycle1, nbSeq1 = readFile(file_title1)

dic_data_tempe = {}
dic_data_tempe["25deg"] = dic_dataSet1

dic_dataCycle1, dic_dataSeq1 = sortData(dic_data_tempe["25deg"])

current_cycle = 10

title = 'Voltage of 15 cycles in function of time for Bat n°1 at 25°C (50A/30A)'

plotTestbenchOverlaidCurves(dic_dataCycle1, "t_cycle", "v_cycle", TIME_LABEL, VOLTAGE_LABEL, title, nbCycle1)

```