# Priority Features

Those are features to be targeted in the next release(s).

* [ ] Fixed point math video
* [ ] Environment setup video
* [x] Add fixed-point mathematics
* [x] Add RD build in the cloud
* [ ] Remove PSI lib porting guide
* [ ] Fix questasim tutorial to avoid the "\olo" prefix which is not compatible with some synthesis tools
  * Idea: Create separate "import sv" tutorial that imports all sources to "work"
* [ ] Add VHDL Rust configuration (see https://github.com/open-logic/open-logic/pull/120)
* [ ] Split figures (PNG per figure with embedded drawio)


# Ideas

## Entities

* Fixed Value(s) VC 
  * multiple constant olo_fix values from python to HDL through one file
* Pulse Shaper (fixed/min duration, hold-off time)
* Full AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* PWM (symmetric/asymmetric, supporting synchronous current measurement)
* Stream Merge
* Stream Split
* spi-slave to AXIlite-master bridge
* Hash Table
* Hash Map
* Video on Associative Entities
* Stream Compressor (merging "any byte enables" to "block transfers")
* PRBS Checker (symmetric to PRBS Generator)

## Tooling/Infrastructure
* Github action to setup GHDL/VUnit
* Linting update (upon release > 3.27)
  * Try making function/procedure arguments indented one level more (requires open-brace for function/procedure indent control)
  * Enforce snail_case function/procedure arguments (requires function_507/508 resp. procedure_509/509 rules)
  * Optimize linting severity
    * Warning where applicable 
    * Treat warnings as errors in CI
    * Requires VSG bugfix
* Dedicated runner PC
  * Allows fixed installation of Vivado/Quartus/Efinity/Modelsim
* Test synthesis for each entity [bloked: runner PC] 
* Move VCs/TBs to olo library (allows using VCs in other projets)
* Make all code VHDL 2008 
  - use "all" keyword for sensitivity lists
  - Document VHDL 2008 (tool settings required)
  - Re-add array of unconstrainted std_logic_vectors
  - Change tool integrations to use VHDL 2008
* Replace to01() from olo_base_pkg_logic by to_01() from ieee.numeric_std (TO_X01 and TO01)
* Tool update
  * Newest VUnit/GHDL/NVC/...
  * Check if VUnit can now do NVC coverage
  * Check surfer viewer
* Describe what workflows are executed when and why
* Followup VSG items
* Add synthesis for all entities as workflow
  * YML based configurations
  * automatic wrapper creation
* Add fusesoc test as workflow
  * Local version to RD build (on PR to main)
  * Remote version upon request
  * Shall use "newest version available"
* Create "Compile oder list"

## Marketing

* Educational videos on different topics
* Blog articles 

## Non backward compatible changes

* olo_base_prbs: Remove PolynomWidth_g (no used anymore, kept for backwards compatibility only)
* remove all unused ports according to VHDL_LS

