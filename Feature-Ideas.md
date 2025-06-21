# Priority Features

Those are features to be targeted in the next release(s).

* [x] CI Synthesis
  * [x] Write YAML based synthesis
  * [x] Create YAML for all areas
  * [x] Fix all tool issues found
  * [x] Setup CI Job
  * [x] Cleanup Python
  * [x] Test runtime on different instance types
  * [x] Add coverage check (--dry-run) to HDL Check
  * [x] Add results.txt to artifacts
* [ ] Various doc things
  * [ ] Document the tool versions used for test synthesis
  * [ ] Describe what workflows are executed when and why
* [ ] Breaking changes 
  - some synth related changes are slightly breaking, hence the next release will be 4.0.0 and we can add the other breaking changes along
  - [ ] Unify polynomials between PRBS and CRC (shall be > 32 bit capable)
  - [ ] Unify the name of ClkFrequency, FreqClk etc.
  - [x] Change olo_fix_rund and olo_fix_saturate to round/sat by default
  - [x] remove all unused ports according to VHDL_LS
  - [x] Make all code VHDL 2008 
    - [x] use "all" keyword for sensitivity lists
    - [x] Document VHDL 2008 (tool settings required)
    - [x] Re-add array of unconstrainted std_logic_vectors (accepted by quartus?)
    - [x] Change tool integrations to use VHDL 2008
* [ ] Add IgnoreArbitration_g to I2c Master, see [issue](https://github.com/open-logic/open-logic/issues/151)
  - Only if still open (feedback pending)

# Ongoing by Contributors
* Pulse Shaper (fixed/min duration, hold-off time)
* PWM 
* Stream Merge
* Stream Split

# Ideas

## Entities

* Fixed Value(s) VC 
  * multiple constant olo_fix values from python to HDL through one file
* Full AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* spi-slave to AXIlite-master bridge (also UART?)
  * Compmae to https://github.com/airhdl/spi-to-axi-bridge
* Hash Table
* Hash Map
* Stream Compressor (merging "any byte enables" to "block transfers")
* PRBS Checker (symmetric to PRBS Generator)

## Tooling/Infrastructure
* Linting update (upon release > 3.27)
  * Try making function/procedure arguments indented one level more (requires open-brace for function/procedure indent control)
  * Enforce snail_case function/procedure arguments (requires function_507/508 resp. procedure_509/509 rules)
* Move VCs/TBs to olo library (allows using VCs in other projets)
* Tool update
  * Newest VUnit/GHDL/NVC/...
  * Check if VUnit can now do NVC coverage
  * Switch to surfer viewer
* Create "Compile oder list"
* Check for latches in CI Synthesis
* [ ] Remove PSI lib porting guide
* [ ] Fix questasim tutorial to avoid the "\olo" prefix which is not compatible with some synthesis tools
  * Idea: Create separate "import sv" tutorial that imports all sources to "work"
* [ ] Split figures (PNG per figure with embedded drawio)
* [ ] Simplify RAM (VHDL-2008 related)
  * Shared function for initialization
  * Use unconstrained array type

## Marketing

* Video on Associative Entities
* LinkedIn article to fixed point design
* Fixed point math video
* Environment setup video

## Non backward compatible changes

* olo_base_prbs: Remove PolynomWidth_g (no used anymore, kept for backwards compatibility only)
* remove all unused ports according to VHDL_LS

