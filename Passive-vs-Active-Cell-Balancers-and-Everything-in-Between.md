# Passive vs Active Cell Balancers and Everything in Between

## Introduction
In modern battery systems every individual cell must pull its weight to protect capacity and lifespan. When cells drift, their state of charge mismatch can lead to under-performance or damage. Two common strategies aim to keep the cells equalised: a simpler method that bleeds off energy and another approach redistributes charge between cells. Passive cell balancing wastes energy by dissipating it as heat to bring all cells to the lowest level. By contrast active cell balancing moves charge from stronger to weaker cells thus preserving usable capacity and improving efficiency. The application’s cost and thermal constraints will typically determine the strategy. 



## Background
When battery packs are unbalanced, the lowest cell limits the performance of the entire pack, reducing the available capacity and overall efficiency. Unbalanced cells can also experience overcharging or deep discharging, which accelerates degradation and poses safety risks such as overheating or even thermal runaway. Proper balancing extends battery lifespan, improves energy utilization, and maintains safe operation across all cells in the system.

## Passive Balancing
Passive cell balancing works by converting electrical energy into heat through resistors to equalize voltage across all cells. When a cell reaches a voltage higher than the set threshold, a transistor connects it to a resistor. The current then flows through the resistor following Ohm’s Law of V=IR, where the current equals the cell voltage divided by the resistor value. As this current flows, the resistor converts electrical energy into heat according to Joule’s Law of P = I^2*R which states that power dissipated is equal to the square of the current multiplied by the resistance. The heat is released to the surrounding environment, gradually reducing the energy stored in the cell.

This process continues until all cells reach a similar voltage level. The higher a cell’s voltage, the longer and stronger the discharge current through its resistor, which causes more energy loss. The balancing rate is affected by the resistor size, transistor duty cycle, and the internal resistance of each cell. Because the energy is dissipated as heat, efficiency decreases, and temperature can rise locally within the pack. Designers must manage this thermal output by spacing resistors or providing heat sinks to prevent localized heating.

In physical terms, passive balancing enforces voltage equilibrium by draining energy from stronger cells until electrochemical potential differences are minimized. The process is simple and stable, but it sacrifices energy efficiency for reliability and ease of control

## Active Balancing

Active cell balancing is based on electromagnetic energy transfer between cells rather than resistive energy loss. When a higher-voltage cell is selected for discharge, its stored electrical energy is converted into magnetic or electric field energy using inductors or capacitors. In an inductive design, the inductor stores energy according to E = ½ * L * I^2. When the switch opens, the collapsing magnetic field induces a voltage that pushes current toward a lower-voltage cell. This process transfers charge while conserving most of the original energy.
In capacitor-based designs, the same principle applies through electrostatic energy storage given by E = ½ * C * V^2. A capacitor is charged by the higher-voltage cell and then discharged into a weaker one. Each cycle moves a small amount of charge until voltage equilibrium is reached across the pack. The system relies on precise switching control to ensure that the timing of energy transfer matches the desired direction of current flow.
Active balancing is therefore a controlled redistribution of stored energy governed by Faraday’s Law and conservation of energy. It achieves higher efficiency by physically moving charge between cells instead of burning it off as heat, resulting in lower thermal stress and better overall utilization of the battery pack.

# ## How to Build the System:
With the modern day world of semiconductors and ICs, chip companies have simplified the battery balancing system. Utilizing the  BQ76905 chip for battery packs with 2-5 cells we can build a system fit to the design requirements. 

1. Define pack requirements. 
Choose chemistry, cell count, and maximum charge voltage. The BQ76905 supports 2 to 5 series Li ion, Li polymer, LFP, or LTO packs and provides monitoring, protection, and host controlled balancing. We will be building our system to a 5S Li-Ion battery pack which has 12.5V-21V with a nominal voltage of 17.5V

2. Select the sense and power topology. 
Place a shunt resistor in series with pack negative between SRN and SRP pins sized for expected current and power loss. Connect BAT and REGSRC to pack positive through appropriate filtering, then use REGOUT as the local supply for the host MCU such as a Teensy or Arduino if desired. 


3. Design the cell sense network.
Connect VC0 to the bottom of cell 1 and VC5 to the top of the stack, with intermediate cells routed to VC1 to VC4B as in the pin description. Add RC filters per the datasheet and respect the input voltage ranges for each VC pin. 


4. Size resistors for internal balancing. 
When a balance FET turns on, current flows through the filter resistors into the internal 80 Ω FET. TI recommends 20 Ω as a minimum to keep the current within the 50 mA per cell limit and to obtain about 35 mA at 4.2 V.


5. Add external FET or BJT paths if higher balance current is needed off of the application notes if needed. 


6. Implement host firmware control. 
Configure protection thresholds, temperature limits, and CB_LOOP_SLOW bits in MCU. Use the CB_ACTIVE_CELLS subcommand (0x0083) to start and stop balancing on selected cells and refresh this command periodically so balancing does not time out. This will be done in the firmware inside the MCU of choice.


7. Verify thermal performance. 
Estimate dissipation for every balanced cell, include the device θJA, and limit the number of simultaneous balanced cells if the temperature rise is high.[ To calculate this, find the total power consumed and multiply it with the ambient thermal resistance. ](https://www.ti.com/lit/an/sluaap7/sluaap7.pdf)


8. Now that the schematic is complete. Finish up the layout and send it for manufacturing. 

References;
https://www.ti.com/product/BQ76905#tech-docs
https://www.ti.com/lit/ds/symlink/bq76905.pdf?ts=1762217300927
https://www.renogy.com/blogs/learn-center/lithium-battery-balancing?srsltid=AfmBOoq9o8uFk9voA-ei770Xiie_Comshme9r6fiieqzSAsyeGZ9CJJs
https://resources.system-analysis.cadence.com/blog/what-is-battery-balancing-and-does-your-system-need-it
https://www.monolithicpower.com/en/learning/resources/battery-balancing-a-crucial-function-of-battery-management-systems?srsltid=AfmBOoo8wpaVn13Bhtn3I1N3rYTmZYY1M_Waw5kbqwr_ks-jf21e4zjr
https://holobattery.com/lifepo4-cell-balancing/