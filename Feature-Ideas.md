# Priority Features

Those are features to be targeted in the next release(s).

* [x] Store efinity tutorial projets (allows building from command-line)
* [x] Add NVC simulator compatibility (PR existing - contributed)
* [x] Modelsim tool integration (vcom script, script to add files to modelsim project)
* [x] Add "Full CI" action (doing GHDL + NVC, later on also vivado compilations and the like)
* [ ] Integrate linting (contribution ongoing)
* [x] Doc: No AXI infrastructure, use hdl-modules for this. Link to PoC and SURF
* [ ] Packet FIFO (allow drop on write, skip/repeat on read)
* [x] SPI Slave
* [x] Handshake clock-crossing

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
* CAM (Content Addressed Memory)

## Tooling/Infrastructure

* Add lattice iCE40 Tutorial (when Lattice provided free license)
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


## Marketing

* Introductory Video
* Educational videos on different topics
* Blog articles 

