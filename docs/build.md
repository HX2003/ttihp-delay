## Overview

This is mixed-signal design, with the `hx_delay_bank` analog macro block being layout by hand, and the digital register control logic written in verilog. Librelane performs place-and-route for the digital block, and integrates the hand-crafted analog macro block.

## Project Structure


| Directory        | Description                                                          |
| ---------------- | -------------------------------------------------------------------- |
| /archive         | Some old stuff / previous iterations                                 |
| /build           | Build outputs for analog macro (automatically generated)            |
| /docs            | Documentation                                                        |
| /schematics      | Xschem schematics and symbols for analog macro                       |
| /src             | Verilog sources, Librelane configuration                             |
| /test            | Verilog testbench (no analog simulation)                             |
| /tile_simulation | Files for simulating the entire integrated design (manually updated) |

## Build Process

The project was created and tested on Ubuntu 24.04.4 LTS. [IHP's guide](https://ihp-open-pdk-docs.readthedocs.io/en/latest/install.html) provide some helpful installation instructions, if not, refer to other official sources. The following tools and libraries were used:


| Dependency                                                | Description                                                |
| :-------------------------------------------------------- | ---------------------------------------------------------- |
| [IHP-Open-PDK](https://github.com/IHP-GmbH/IHP-Open-PDK)  | PDK for SG13G2 / SG13CMOS5L process node                   |
| [Librelane](https://github.com/librelane/librelane)       | ASIC implementation flow infrastructure                    |
| [Klayout](https://https://www.klayout.de/)                | Layout viewer and editor                                   |
| [Klayout python](https://pypi.org/project/klayout/)       | Standalone distribution of KLayout’s Python API           |
| [Klayout-pex](https://pypi.org/project/klayout-pex/)      | Python package to perform parasitic extraction             |
| [Xschem](https://xschem.sourceforge.io/stefan/index.html) | Schematic circuit editor                                   |
| [Magic](https://github.com/rtimothyedwards/magic)         | Used for lef file generation and parasitic extraction      |
| [Ngspice](https://ngspice.sourceforge.io/)                | SPICE analog circuit simulator                             |
| [Xyce](https://xyce.sandia.gov/)                          | SPICE-compatible high-performance analog circuit simulator |

While most simulations have been written for Ngspice, Xyce was sometimes used.

Caution ⚠️: The IHP Open PDK is in active development, and the PDK's directory structure may change, so scripts/commands may need to be updated in the future. [This version of IHP-Open-PDK](https://github.com/IHP-GmbH/IHP-Open-PDK/tree/970a7688e7dcce2a6172797df9ef47bde2f60f9f) was used.

Caution ⚠️: For the purposes of this submission, the environmental variable `PDK` is set to `ihp-sg13g2`. This submission is targeting SG13G2 not SG13CMOS5L. (But it could be adapted for SG13CMOS5L)

Tips 🛈: To massively speed up Ngspice simulation, edit the file `$PDK_ROOT/$PDK/libs.tech/ngspice/.spiceinit`, and enable multithreading using `set num_threads=16` (accordingly to your system), and enable KLU solver using `option klu`, but KLU solver may not work correctly for all scenarios.

Tips 🛈: Xyce installation is troublesome, if you want to use, you have to compile the **parallel** version of Xyce by yourself. Ngspice is easier to install.

### Automation script to create analog macro block

To help automate some these processes, an automation script was written to aid in

* generating flattened .gds file for the whole macro / part of the macro (using klayout python)
* generating .lef file from flattened .gds layout for the whole macro (using magic)
* running parasitic extraction from flattened .gds layout for the whole macro / part of the macro (using klayout-pex)
* generating netlist from .sch schematic and .sym schematic symbol for LVS purposes (using xschem)
* running simple pin order check between extracted parasitics netlist and Xschem schematic netlist

The outputs are found in `/build` directory. You will observe quite a number of files being generated. This is because in addition to the whole macro, the script also generates children designs so that they can be more easily tested in isolation.

### Manual task: Layout in Klayout

The majority of the macro (wires, transistors) are drawn manually. PCells from the PDK were used occasionally for some transistors, and the resistor.

### Manual task: DRC check in Klayout

Although the Github Actions do perform DRC check on the whole design,
IHP PDK has a Klayout tool that enables quick DRC checks for whole macro / part of the macro.

### Manual task: LVS check in Klayout

IHP PDK also has a Klayout tool that enables quick LVS checks for whole macro / part of the macro. Ensure the LVS is run with the following options:


| Option                     | Reason                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Run mode set to`flat`      | Flat is the default config. The hierarchy of gds layout is not exactly like the xschem schematics, while mostly similar, there are some differences, especially with the mux, since it was designed before the schematics were even drawn, for example, there is no`hx_mux_predecoder.sch` yet, the schematics can be improved to make it be aligned with the hierarchy of gds layout. |
| Tap extraction is disabled | It is difficult to represent taps in the schematic, as they depend on the layout, e.g tap ring, whose size is only known after layout.                                                                                                                                                                                                                                                   |

You should compare the layout with the netlists that are generated in the `/build/spice_schematic_netlist/` directory. Please note however, LVS does not fully pass, due to the resistor `sub!` substrate tap mismatch issue. Moreover, I'm facing some issue with LVS getting stuck and not being able to complete.

### Manual task: Updating .sym port declaration

The port order between the .sym schematic symbol file and the .pex.spice extracted parasitic netlist must be identical for the simulations to work correctly. Moreover, the .sym and .sch files are used to generate the netlist for manual LVS checking, as well as ensuring the macro .lef file correctly indicates the direction (input/output) of the pins.

Below is an example of the port declaration:

```
format="@name @@VDD @@VSS @@DELAY_CELL_OUT_INV @@DELAY_CELL_OUT @@DELAY_CELL_IN @@DELAY_VBIASP @@DELAY_VBIASN @symname"
```

### Manual task: Running analog simulations for macro

To launch Xschem, navigate to the downloaded project directory in your command terminal and enter the following (change the path as necessary):

```shell
export XSCHEM_USER_LIBRARY_PATH=/home/hx2003/Desktop/ttihp-delay/schematics
xschem schematics/delay_line_with_mux_dll_test.sch --rcfile $PDK_ROOT/$PDK/libs.tech/xschem/xschemrc
```

Note: All cells/schematic/symbols are prefixed with hx_ to avoid conflicts with the Xschem library. For example ‘delay_line’ is an existing device in Xschem.

Other than the schematics of the actual analog macro, the following schematics are used to manually test full/various components of the design. Either pre-layout, or post-layout parasitic extracted netlist can be used to verify the design.


| Schematic                        | Description                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| delay_line_with_mux_dll_test.sch | Tests only a single delay line with mux and DLL. Slave delay lines, which would normally share the same control voltage, are not tested here.                                                                                                                                                                                                   |
| delay\_line\_with\_mux\_test.sch | Tests only a single delay line with mux, with no DLL. A fixed bias voltage is supplied to the delay line. Without DLL, verifying the exact delay value is not the point of this test. Runs multiple simulations across all 32 taps to verify that the delay is proportional to the tap value and that the rise and fall delays are well balanced |

### Manual task: Running analog simulation for entire design

To verify the integration of the analog macro and digital blocks, an analog simulation can be run on the full design post-layout. The full design is generated from Librelane place-and-route process. This essentially tests the file used for submission to Tiny Tapeout. It took > 12 hours to simulate 3000ns at 10ps timestep.

1. Either run the hardening locally, or download the `tt_submission` artifact from Github Actions. Copy `tt_um_hx2003_delay.gds` into `/tile_simulation` directory.
2. Run `tile_parasitic_extraction.ipynb` to generate the `tt_um_hx2003_delay.pex.spice` file for simulation.
3. Check the the port declaration in `tt_um_hx2003_delay.sym` is in the same order as `tt_um_hx2003_delay.pex.spice`. If not, manually update it.
4. Launch Xschem by navigating to the downloaded project directory in your command terminal and enter the following (change the path as necessary):

```shell
export XSCHEM_USER_LIBRARY_PATH=/home/hx2003/Desktop/ttihp-delay/tile_simulation
xschem tile_simulation/tile_test.sch --rcfile $PDK_ROOT/$PDK/libs.tech/xschem/xschemrc
```

5. Ctrl + Left Click the corresponding arrow to start simulation. (Now, for some reason Xyce simulator is getting stuck, so I used Ngspice instead).
6. After simulation is complete, Ctrl + Left Click the corresponding arrow to load the waves.

**What the test should do**
The test initializes the design, and writes the tap values of 2, 6, 7, 18, and 31 to registers addresses 0, 1, 2, 3, 4 respectively. The graph should show that the channel 0, 1, 2, 3 and the reference clock output are delayed accordingly.

## Additional notes

Some extra things of note, to remind myself:
