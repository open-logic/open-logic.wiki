# Priority Features

Those are features to be targeted in the next release(s).

* [x] Integrate VSG Linting
* [ ] Add lattice iCE40/Yosys Tutorial (if the tools behaves reasonable)
* [x] Add Microchip/Libero Tutorial (if the tool behaves resonable)
* [ ] Add Orbit Package Manager?
* [x] Modify Clock Crossings to allow for 2-4 sync stages (configurable)
* [x] Clock Crossing Video (created but not published yet)
* [x] Integration of VUnit and VSG with VSCode
* [ ] Environment setup video
* [ ] Optimize Clock-Crossing latency (make output reg in olo_base_cc_pulse optional)
* [ ] CRC function
* [ ] CRC entity

# Ideas

## Entities

* Pulse Shaper (fixed/min duration, hold-off time)
* Fully AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* PWM (symmetric/asymmetric, supporting synchronous current measurement)
* Stream Merge
* Stream Split
* Hash table
* Gearbox (N:M not N:1 or 1:N with changes)
* SImplified CAM (allowing to clear an address and read an address)
* spi-slave to AXIlite-master bridge

## Tooling/Infrastructure

* Optimize linting severity
  * Warning where applicable 
  * Treat warnings as errors in CI
* Dedicated runner PC
  * Allows fixed installation of Vivado/Quartus/Efinity/Modelsim
* Test synthesis for each entity [bloked: runner PC] 
* Move VCs/TBs to olo library (allows using VCs in other projets)
* Make all code VHDL 2008 
  - use "all" keyword for sensitivity lists
  - Document VHDL 2008 (tool settings required)
  - Re-add array of unconstrainted std_logic_vectors
  - Change tool integrations to use VHDL 2008
* Replace to01() from olo_base_pkg_logic by to_01() from ieee.numeric_std
* Tool update
  * Newest VUnit/GHDL/NVC/...
  * Check if VUnit can now do NVC coverage
  * Check surfer viewer


## Marketing

* Educational videos on different topics
* Blog articles 

