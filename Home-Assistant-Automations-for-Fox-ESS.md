# Overview

Run an Energy Management Automation to control the charge period the night before, based upon the Solcast future PV output for the day ahead. 

You can base your automations upon the future PV predictions, along with the size of your battery, PV Array and load utilisation. 

For context, I run a 3.7Kwh inverter, with 16kwh battery - which fits nicely into my 4 hour 'off-peak charge window' and accommodates reasonably my daily usage of around 14-20kwh.

These timings won't work for everyone but should give a really good indication of how to configure and progress the automation of charging.

![Screenshot 2023-09-19 at 19 04 32](https://github.com/sofapi/HA_Automations/assets/33787797/bcffc035-2b6e-49a5-9a13-b23c2d4bfc77)

This guide also adds in consideration for an entity, and gauge which you can populate on your dashboards to keep a log of charge times:

![Screenshot 2023-09-19 at 19 08 11](https://github.com/sofapi/HA_Automations/assets/33787797/50037e69-7b82-4c4e-ae28-c33b46bd1668)

### **Pre-requisites:**
* It is assumed you will have the Solcast Add-on installed to continue, I have successfully incorporated this one: [https://github.com/oziee/ha-solcast-solar](https://github.com/oziee/ha-solcast-solar).
* Home Assistant successfully installed, with some working knowledge of your way around.
* A direct connection to your Fox Ess solution via Modbus (preferably this one: [https://github.com/nathanmarlor/foxess_modbus](https://github.com/nathanmarlor/foxess_modbus))


## Scheduled Automations 

### Automation 1
Reset to 0 and prevent discharge
I have found you need to reset both charge periods to 00:00 - if you don't do this you can have remnants from previous days, or sometimes errors that say there's already data present in charge Window 1, or 2.  So, in the interest of a clean slate each day firstly create an Automation to reset the daily charge windows. I also add a default period where the battery prevents discharge between 00:30 and 04:30 and the house consumes GRID in the cheap rate... why consume battery energy when it's cheap? 

* Create a new automation and configure the trigger to be a Fixed Time, in my case 22:30 each day.  
* Select Call Service and choose "Fox Ess - Modbus: Update Charge Period" 
* Drop down the device box and select your inverter. _(If you want to do this in YAML you'll need your inverter ID. Go to the three dots on this new service and hit show in YAML, this will reveal your ID, you should take a note of this). _ 
* RadioCheck Time Period 1 enter 00:00 and de-select charge from grid and force charge. Repeat the same steps now for Time period 2.
* Repeat this step one more time, and now enter your protected discharge period (in my example 00:30 - 04:30). Remember to check the Enable Force Charge selector and NOT charge from grid.

![Screenshot 2023-09-19 at 19 51 59](https://github.com/sofapi/HA_Automations/assets/33787797/f662bbeb-ab96-49ac-929d-af0913d02cb9)

### Automation 2
1 Hour of charge for a high PV day forecasted but low SoC.
Now that you understand the basics of charging, we focus on 'Conditions' to make our next part more advanced. This first automation is designed to get you through to the morning with one hour of charge, if tomorrow is sunny but you're also low on battery. 

![Screenshot 2023-09-19 at 19 55 54](https://github.com/sofapi/HA_Automations/assets/33787797/dfc12d32-1dd3-459d-bea0-993422a465d9)

* Create a new automation and configure the trigger to be a Fixed Time, in my case 23:45 each day (this is then as close to empty as I can push it).  
* Now Click 'Add Condition' this means **all** conditions have to be met in order to take action.
* Condition 1 - Add Device: Solcast PV Forecast and choose the condition; _Current Solcast PV Forecast Forecast Tomorrow energy_ - then select above 14 (this is measured in KwH).
* Condition 2 - Add Device: FoxEss - Modbus & select: _Current Battery SoC battery level_ below **15** (percent)
* Select Call Service and choose "Fox Ess - Modbus: Update Charge Period" 
* RadioCheck Time Period 1 enter 00:30 - 01:30 and select both charge from grid and force charge.


### Automation 3
2 Hour(s) of charge - medium PV forecasted.
This automation is designed against an average sunny day, after house load it will leave me nicely in 20-30% capacity by the end of the day. 

* Create a new automation and configure the trigger to be a Fixed Time, in my case 23:45 each day (this is then as close to empty as I can push it).  
* Now Click 'Add Condition' this means **all** conditions have to be met in order to take action.
* Condition 1 - Add Device: Solcast PV Forecast and choose the condition; _Current Solcast PV Forecast Forecast Tomorrow energy_ - then select above, typing 8 and in below, typing 14 (this is measured in KwH).
* Condition 2 - Add Device: FoxEss - Modbus & select: _Current Battery SoC battery level_ below **40** (percent)
* Select Call Service and choose "Fox Ess - Modbus: Update Charge Period" 
* RadioCheck Time Period 1 enter 00:30 - 02:30 and select both charge from grid and force charge.

![Screenshot 2023-09-19 at 20 23 23](https://github.com/sofapi/HA_Automations/assets/33787797/2edb2876-68d0-438a-a792-49bd421b6e83)

### Automation 4
1 Hour(s) of charge - medium PV forecasted but high SoC.
This automation is designed against an average sunny day, after house load it will leave me nicely in 20-30% capacity by the end of the day. 

* Create a new automation and configure the trigger to be a Fixed Time, in my case 23:45 each day (this is then as close to empty as I can push it).  
* Now Click 'Add Condition' this means **all** conditions have to be met in order to take action.
* Condition 1 - Add Device: Solcast PV Forecast and choose the condition; _Current Solcast PV Forecast Forecast Tomorrow energy_ - then select above, typing 8 and in below, typing 14 (this is measured in KwH).
* Condition 2 - Add Device: FoxEss - Modbus & select: _Current Battery SoC battery level_ below **60** (percent)
* Select Call Service and choose "Fox Ess - Modbus: Update Charge Period" 
* RadioCheck Time Period 1 enter 00:30 - 01:30 and select both charge from grid and force charge.


### Automation 5
4 Hour(s) of charge - low PV forecasted and less than 80%.
This automation is designed against a poor sunny day, after house load it will leave me nicely in 20-30% capacity by the end of the day. 

* Create a new automation and configure the trigger to be a Fixed Time, in my case 23:45 each day (this is then as close to empty as I can push it).  
* Now Click 'Add Condition' this means **all** conditions have to be met in order to take action.
* Condition 1 - Add Device: Solcast PV Forecast and choose the condition; _Current Solcast PV Forecast Forecast Tomorrow energy_ - then select above, typing 0 and in below, typing 8 (this is measured in KwH).
* Condition 2 - Add Device: FoxEss - Modbus & select: _Current Battery SoC battery level_ below **80** (percent)
* Select Call Service and choose "Fox Ess - Modbus: Update Charge Period" 
* RadioCheck Time Period 1 enter 00:30 - 04:30 and select both charge from grid and force charge.

![Screenshot 2023-09-19 at 20 35 29](https://github.com/sofapi/HA_Automations/assets/33787797/d1885963-5841-4cbd-aa04-8d08785fccfc)

### Extra Option:
To add the entity so you can track charge times and produce a gauge on your dashboard add the following into your configuration.yaml 
    
    input_select:
      charge_duration_select:
        name: "Charge Duration Select"
        options:
         - "0"
         - "1"
         - "2"
         - "3"
         - "4"
        Initial: "0"

You can then add this to your Dashboard by adding the entity 'Charge Duration Select' as a gauge and have your automation add however many hours you configured in your automation. 

![Screenshot 2023-09-19 at 19 07 34](https://github.com/sofapi/HA_Automations/assets/33787797/85d315a7-750a-44e9-bf75-1dfd380d0024)

You can also add the following to your automations: 

    service: input_select.select_option
    data:
      option: "X"
    target:
      entity_id: input_select.charge_duration_select
    
Remember to replace X in each automation with how many hours you are charging for. 