# Welcome to the SHRP2 wiki!

### This wiki documents the sketch model tools the Atlanta Regional Commission (ARC) used during the SHRP2 grant process.

## In This Repository You'll Find
* The spreadsheets reflecting inputs and outputs and the RSPM model 
* The code for the scenario visualization tool [after ARC releases the tool in Q4 2017].
* The files and code the corresponding Scenario Testing Procedures and Results technical memo to help in reproducing the modeling work done by ARC. 

## Sketch Tool Used
* Impacts 2050
    * [User Guide (link)](http://onlinepubs.trb.org/onlinepubs/nchrp/nchrp_rpt_750-v6_usersguide.pdf )
    * Calibrated Model (tab 1: main menu) – file name: Impacts2050_ARC 
        * Inputs
             * Scenarios
                - Tab 2: Full Steam Ahead
                - Tab 3: Tech Reigns
                - Tab 4: Green Growth
                - Tab 5: Fierce Headwinds
            * Baseline Data
                -  Demographic (Tab 6: Demographic Initial Values)
                - Employment (Tab 7: Employment Initial Values)
                - Land Use (Tab 8: Land Use Initial Values)
                - Transportation Supply (Tab 9: Transportation Supply Initial Values)
                - Demographic Transition Rates (Tab 10: Demographic Transition Rates) 
                - Demographic Seed Matrix (Tab 11: Demographic Seed Matrix)
                - Travel Behavior Models (Tab 12: Travel Behavior Models)
        * Outputs
            * Table 13: Outputs
            * Table 14: Outputs Charts
* RSPM 
   * [User Guide (link)](https://github.com/gregorbj/RSPM)
        * Explanation for Additional Model Inputs: Design for Incorporating Autonomous Vehicles in the Regional Strategic Planning Model (RSPM)
   * Model Inputs and Outputs- file name: RSPM_ARC
        * Inputs
            * Column labeled “scenario”. All 364 permutations available in the online visualization tool are included.
            * Base Scenarios with altered sociodemographic, land use, and transportation inputs: 
                - Full Steam Ahead – L1
                - Fierce Headwinds- L2
                - Tech Reigns- L3
                - Green Growth- L4
            * Arterial Lane Mile Growth
                - Low: Planned growth from the Regional Plan (3%)- R1
                - Medium: Double the planned growth (6%)- R2
                - High: Triple the planned growth (9%)- R3
            * Transit Service Growth
	        - Low: Planned growth from the Regional Plan (70%)- T1
	        - Medium: Double planned growth (140%) -T2
	        - High: Triple planned growth (210%) -T3
            * Autonomous Vehicles/Carsharing
                - Low: No autonomous vehicles or carsharing available -A1
                - Medium: Limited autonomous vehicles and carsharing available –A2
                - High: Full deployment of autonomous vehicles and carsharing – A3
            * Congestion Charges
                - Low: No congestion charges- C1
                - Medium: Limited congestion charges on limited access highways- C2
                - High: Extensive congestion charges on limited access highways, and less, but significant on arterial highways- C3  
        * The four scenarios are:
            * L1R1T1A1C1- Full Steam Ahead
            * L2R1T1A1C1- Fierce Headwinds
            * L3R1T2A3C1- Technology Reigns
            * L4R1T3A2C2- Green Growth 
<br /> All other combinations are permutations available within the online scenario visualization tool. 
       * Outputs
            * Columns B-T in RSPM_ARC
* REMI
    * [User Guide (link)](http://www.remi.com/products/transight)
    * Model Inputs and Outputs- file name: REMI_ARC
       * Inputs
            * Tab: REMI Simulation inputs
                - Column B lists the specific variable altered
                - Column B lists the variable type
                - Column D lists the relevant detail (age, sector etc.)
                - Column E lists the county for which it was altered
       * Outputs
            * Tab: REMI_Simulation outputs 

***
![ARC Logo](http://www.stormthewatershed.com/assets/img/arc-logo.png)