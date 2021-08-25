```python
from dataset_testbench_pkg.Functions_TestbenchPlotCurves import *
from utilities_pkg.Utilities_PlotCurves import *
from utilities_pkg import *
from dataset_testbench_pkg import *

file_title1 = 'dataset_testbench_files/20210803_Cycle50A_LiFePO4_BATCONNECT_bat2_CA5.txt'


print('         ################################ \n '
          'Sort data according to the cycles and the sequences \n'
          '         ################################')
dic_dataSet1, nbCycle1, nbSeq1 = readFile(file_title1)

dic_data_tempe = {}
dic_data_tempe["25deg"] = dic_dataSet1

dic_dataCycle1, dic_dataSeq1 = sortData(dic_data_tempe["25deg"])

##########
# plot voltage curves in function of time for 15 cycles and 2 different temperatures
##########
current_title='Current in function of time for 15 cycles at 25°C for Bat n°1'
volt_title='Voltage in function of time for 15 cycles at 25°C for Bat n°1'
titleVoltCurrent='Voltage and current in function of time for 15 cycles at 25°C for Bat n°2'

plotCurve2yAxis(dic_dataSet1["time"], dic_dataSet1["current"], dic_dataSet1["voltage"],titleVoltCurrent, TIME_LABEL,CURRENT_LABEL, VOLTAGE_LABEL)
```