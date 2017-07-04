# Welcome to the FMaxCat wiki!
# Update in progress
# Overview

The purpose of this document is to give an overview of FMAX CAT and how to use the tool. The FMAX CAT tool greatly improves time taken to achieve timing closure by generating Manual Logic Duplication constraints and Fitter over-constraints.

The basic scenario where the register duplication will help in timing is when analyzing a critical path where the source register has high fanout. Manually, user has to identify the source register which has high fanout to give duplicate atom constraints. It consumes lot of time. To overcome the manual efforts, MLD_CAT tool comes into picture. The MLD_Cat tool is used to automate the duplicate atom constraint generation. It takes quartus project information as an input, runs the timing analysis to generate qsf file. This generated QSF file has to be sourced into the main QSF file.

The Fitter over-constraints are added on paths which are likely to fall into failing paths category. We have worked out certain set of criteria based on experience and generate them for paths meeting these criteria. For example, nodes with paths between DSP and memory blocks are always among failing paths. These constraints are generated in individual SDC file and has to be sourced into the main SDC file.

Apart from generating the constraints, the tool also automates the seed sweep and failing path analysis. After seed sweep has been run, the tool analyses cross-seed violations and presents them in form of CSV file. Also Fmax and no. of failing paths in each seed is reported in form of CSV file.

From the cross-seed violations report, the tool can generate the fitter over constraints for the paths which are common across more than configurable number of seeds.
The seed sweep, failing path analysis and addition of common failing paths can be repeated in loop for more than 1 iteration.

## Procedure for running FMAX Cat Tool
1.	To use FMAX Cat tool, system console needs to be launched first. This can be done by clicking on Tools -> System Debugging Tools -> System Console within Quartus II software. (refer Figure below).

![System Console](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/system_console.jpg)

2.	Now System console window opens and Tcl console is ready after a welcome message appears on console.

![Console Window](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/console_window.jpg)

3.	After system console terminal is ready, browse to the FMAX Cat tool folder using “cd” command. (Note you have to use ‘/’ path separator if using system console in Windows PC). e.g., cd E:/XXX_tools
4.	Ensure the present working directory using “pwd” command and then type following command “**source BigCat_Tool.tcl**”
5.	A GUI will appear as shown in following figure . (Note: It may take a 2-3 seconds for GUI to appear completely. Wait until a screen similar to figure below appears).

![Integrated Cat](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/integrated_cat.jpg)

6.	Follow the steps below
7.	Enter the fields required under Input Configuration heading
8.	First one is the Quartus installation path. Select the path where Quartus version to be used is installed upto the quarus/bin64/ or quartus/bin/ directory.
9.	Next, point to the QPF file of the project to be analyzed.
10.	Next, point to the main SDC file of the project to be analyzed.
11.	Last, enter the name of clock on which timing has to be closed. Note that the name of the clock should be the way it appears in timing reports.
12.	The ‘Flow’ section has multiple check boxes where the user can select the operation to be performed. Note that the ‘Repeat Step 2 to 4’ should be **set to any non-zero** value from the drop down.

![Flow Sel](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/flow_sel.jpg)

13.	Select ‘MLD Constraint’ check box which displays the MLD settings options.
14.	Next enter MLD settings

![MLD Setting](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/mdl_settings.jpg)

15.	MLD CAT tool allows constraints to be generated for entire project (“TOP” level) or for individual modules in the project (“BLOCK” level) eg., DPD.
16.	Select the level required from the drop down list.
17.	MLD Destination Threshold field defines the fanout value above which a node needs to be considered for duplicate node generation. Enter required value.
18.	MLD Group threshold defines the threshold number for grouping duplicate nodes. Enter required value.
19.	For generating max delay constraints enter the following fields

![Max Delay](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/max_delay.jpg)

20.	MAX fanout Threshold field defines the fanout value above which a node needs to be considered for max_delay constraint generation. Enter required value.
21.	Then enter no. of modules (as it appears in quartus hierarchy) for which max_delay constraints are to be generated. The modules which have failing paths should be entered. At present constraints can be generated for a maximum of 10 modules.
22.	Next add input details for running seed sweep.

![Seed Sweep](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/seed_sweep.jpg)

23.	Select the directory path where the seed sweep projects should be created.
24.	Select number of compilations to be run in parallel. If the design is large, running parallel compilations may severely slow down the PC.
25.	Next enter how many seeds should be tested and order in which they will be compiled.
26.	Finally click on START button to start the flow in the same order as mentioned in the GUI.
27.	The Message/Warning textfield below shows the status of generation.

![Generation Start](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/constraints_message.jpg)

![Generation Running](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/generation.jpg)

![Generation Completed](https://github.com/OpenSourceRemoteRadio/FMaxCat/blob/master/doc/images/generation_completed.jpg)

28.	The constraints generation can take time between 2 mins – several hours depending on the size of project. Hence we have to wait patiently until we get the message says “Constraints Generation Finished”. (Note: Avoid clicking on Generate Constraints button multiple number of times as it will invoke Quartus timeQuest Analyzer multiple number of times creating further delay).
29.	MLD/max_delay constraints are generated in Fmax_Cat folder in the project directory and are sourced into main QSF file and SDC files respectively.
30.	The current status or progress is updated in the Message/Warning section and also TCL console window.
31.	When all processes are completed, a completion message is displayed in the Message/Warning section.
