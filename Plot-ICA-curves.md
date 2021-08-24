
<span style="color:orange">
Here is an example of main for the LAAS Testbench data. It plots the IC curves for the chosen number of cycle and the chosen `dic_dataSeq`.
</span>

<br>
<br>

```python
from dataset_testbench_pkg.Functions_TestbenchPlotCurves import *
from utilities_pkg.Utilities_PlotCurves import *
from utilities_pkg import *
from dataset_testbench_pkg import *

#################################################
#                   VARIABLES
#################################################

file_title1 = 'dataset_testbench_files/20210803_Cycle50A_LiFePO4_BATCONNECT_bat1_CA1.txt'
file_title2 = 'dataset_testbench_files/20210817_Cycle50A_12deg_LiFePO4_BATCONNECT_bat1_CA1.txt'

#################################################

dic_dataSet1, nbCycle1, nbSeq1 = readFile(file_title1)
dic_dataSet2, nbCycle2, nbSeq2 = readFile(file_title2)

dic_data_tempe = {}
dic_data_tempe["25deg"] = dic_dataSet1
dic_data_tempe["12deg"] = dic_dataSet2

dic_dataCycle1, dic_dataSeq1 = sortData(dic_data_tempe["25deg"])
dic_dataCycle2, dic_dataSeq2 = sortData(dic_data_tempe["12deg"])


##########
# plot ICA curves
##########
plotTestbenchICASeq(dic_dataSeq1, int(nbCycle1))

```