# Priority Features

Those are features to be targeted in the next release(s).

* [ ] Integrate linting (contribution ongoing)
  * Option 1: VSG 
  * Option 2: Linty
* [x] Packet FIFO (allow drop on write, skip/repeat on read)
* [x] CAM (Content Addressed Memory)
* [x] Add Synplify Pro attributes
* [ ] Add lattice iCE40 Tutorial (when Lattice provided free license)
* [x] Link to youtube in doc
* [x] UART
* [x] Video "how to contribute"

# Ideas

## Entities

* Pulse Shaper (fixed/min duration, hold-off time)
* Fully AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* PWM (symmetric/asymmetric, supporting synchronous current measurement)
* Stream Merge
* Stream Split
* Hash Map
* Gearbox (N:M not N:1 or 1:N with changes)
* SImplified CAM (allowing to clear an address and read an address)
* spi-slave to AXIlite-master bridge

## Tooling/Infrastructure

* Use other Publish Test Results Action
  * The current one does overwrite results from nvc with ghdl results
* Dedicated runner PC
  * Allows fixed installation of Vivado/Quartus/Efinity/Modelsim
* Test synthesis for each entity [bloked: runner PC] 
* Move VCs/TBs to olo library (allows using VCs in other projets)
* Make all code VHDL 2008 
  - use "all" keyword for sensitivity lists
  - Document VHDL 2008 (tool settings required)
  - Re-add array of unconstrainted std_logic_vectors
  - Change tool integrations to use VHDL 2008
* Linting with Linty
  * How to configure coding style?
  * How to call it from CI flows?
* Replace to01() from olo_base_pkg_logic by to_01() from ieee.numeric_std
* Tool update
  * Newest VUnit/GHDL/NVC/...
  * Check if VUnit can now do NVC coverage
  * Check surfer viewer


## Marketing

* Educational videos on different topics
* Blog articles 
* Video "which clock crossing to use"

