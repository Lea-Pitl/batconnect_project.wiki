
<span style="color:orange">
Here is an example of main for the LAAS Testbench data. It plots the capacity in function of time for two different temperature tests
</span>.

<br>
<br>


```python
dic_dataSet1, nbCycle1, nbSeq1 = readFile(file_title1)
dic_dataSet2, nbCycle2, nbSeq2 = readFile(file_title2)

dic_dataCycle1, dic_dataSeq1 = sortData(dic_dataSet1)
dic_dataCycle2, dic_dataSeq2 = sortData(dic_dataSet2)
bat_data = 0
current_cycle = 10

##########
# plot a voltage/capacity curve for 12°C and 25°C on one figure
##########
voltage1 = dic_dataSeq1["V_c"][current_cycle]
capacity1 = dic_dataSeq1["Q_c"][current_cycle]
voltage2 = dic_dataSeq2["V_c"][current_cycle]
capacity2 = dic_dataSeq2["Q_c"][current_cycle]

plotCurve1yAxis(voltage1, capacity1, VOLTAGE_LABEL,
                CAPACITY_LABEL, 'green', bat_data, '25°C')
plotCurve1yAxis(voltage2, capacity2, VOLTAGE_LABEL,
                CAPACITY_LABEL, 'orange', bat_data, '12°C')


plt.title(
    'Capacity in function of voltage for one charge for two different temperatures')
plt.grid(linestyle='-', linewidth=0.5)
plotShow()
```