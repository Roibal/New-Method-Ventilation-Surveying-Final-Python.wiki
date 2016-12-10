#Welcome to the 'New Method of Ventilation Engineering Data Collection and Analysis' Python Project wiki!

##Introduction

The Ventilation Data Collection and Analysis Toolbox was developed by Joaquin Roibal from May 2016 until December 2016 as Master's of Science degree independent study project at the New Mexico Institute of Mining and Technology http://www.nmt.edu . The primary focus of this project was to develop an effective, low cost methodology to collect data for the purpose of automating ventilation surveying tasks for the mining engineering industry.

#Methodology
Python software was developed to perform many of the tasks required by Ventilation Engineers. Data Collection and Analysis was considered. This software is implemented using a Raspberry Pi Sense HAT. The low cost of data collection and ability to develop new insights will decrease the cost of Mine Ventilation and provides new areas for research.

##How To Use Raspberry Pi Sense Hat Specific Weight Air Calculator Python Code

Python Code was developed to accept user input from Raspberry Pi Sense Hat which will automatically calculate the specific weight of air (in metric) and display the value on LED screen. [A Great Guide to setting up Raspberry Pi](http://lifehacker.com/the-always-up-to-date-guide-to-setting-up-your-raspberr-1781419054)
 
* Assemble Raspberry Pi and Sense Hat [$35 + $40 = $75]
* [Raspberry Pi HighPi Case $13.41](https://www.amazon.com/HighPi-Raspberry-Pi-Case-HiFiBerry/dp/B016954T3I) 
* Download repository of ventilation python code
* Open Terminal, change directory to location of sense_hat_datacollect.py and type "sudo python3 sense_hat_datacollect.py" . This program will print calculated values to terminal screen and display calculated specific weight of air value to Raspberry Pi Sense Hat LED screen.

##Engineering Application

A major requirement for underground mining is proper ventilation to ensure the health and comfort of mining personnel. Ventilation of mines requires large amounts of financial capital and high operation cost. Ventilation systems are designed by engineers to provide an adequate amount and quality of air determined by the Mine’s characteristic curve. Mining Ventilation systems are designed using computational 3-D modelling software such as Ventsim. Ventilation Design requires a ventilation survey to be performed which empirically derives values for flow, resistance and friction factors. This presentation will outline a software program which allows input of measured values (wind speed, wet-bulb/dry-bulb temperature, airway sizing) to automatically calculate the required values of flow, pressure loss, mine resistance and friction factors.

##Purpose 

Benefits:
* Providing standardized, accepted way to perform data analysis for mine ventilation system
* Allows much more rapid analysis of ventilation surveying data, resulting in lower costs and higher design efficiency
* Simplification of a complex analysis (ventilation survey) is improved for mining engineers and companies

##Problem Statement 

* Design and analysis of Ventilation Networks in underground mining requires knowledge of fluid dynamics, thermodynamics and Flow/Resistance factors. 
* Determination of Total Mine Resistance and Optimization of Fan Curve is challenging, and the calculation of resistances, friction factors, flow requires substantial calculations.
* Large amounts of data is collected and must be analyzed to gain useful information from a mine ventilation survey. 

##Completed Work
* Python Program was developed to calculate specific weight of air using Raspberry Pi and Sense Hat
* All Code and Instructions were uploaded to GitHub 
