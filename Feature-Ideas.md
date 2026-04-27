# Priority Features

Those are features to be targeted in the next release(s).

* [ ] NVC Coverate Simulation - ongoing but blocked
* [ ] Disable vopt in Modelsim
* [x] Improved Packet Fifo
  - Throughput optimization
  - Maximum packet size
* [x] Sample and Hold
  - Init value fixed-point (Real + Fmt) or Int or Vector
  - Init value "Valid=1" or "Valid=0"
* [x] Complex Adder
* [x] Complex Multiplier
  - Parallel I/Q
  - TDM I/Q
  - Includes complex mixer
* [x] Complex Mixer
* [x] Multiply-accumulate
  - Vendor independent DSP slice description
* [x] Add infos from NLnet inclusion meeting
  - Code of Conduct ongoing (check copyright of [Rust Code of Conduct](https://rust-lang.org/policies/code-of-conduct/))

# Ongoing by Contributors
* Hash Table

# Ideas

## Entities

* [ ] Real to Complex Mixer
* [ ] complex to real mixer
* [ ] Moving Average
* [ ] Deficit RR arbiter (contribution rene)
* Fixed Value(s) VC 
  * multiple constant olo_fix values from python to HDL through one file
* Full AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* spi-slave to AXIlite-master bridge (also UART?)
  * Compmae to https://github.com/airhdl/spi-to-axi-bridge
* Stream Compressor (merging "any byte enables" to "block transfers")
* PRBS Checker (symmetric to PRBS Generator)
* Sample and Hold (simplifies fix-tutorial)
* Extend *olo_base_rate_limit* with packet modes
  * *PACKETS* - number of packets per period (last based)
  * *PACKET_BEATS* - same as *BLOCK* but completing the last packet (and carry over the additional beats to the counter for the next period?)

## Tooling/Infrastructure
* Check for combinatorial loopy in CI synthesis
* Linting update (upon release > 3.27)
  * Try making function/procedure arguments indented one level more (requires open-brace for function/procedure indent control)
  * Enforce snail_case function/procedure arguments (requires function_507/508 resp. procedure_509/509 rules)
* Tool update
  * Newest VUnit/GHDL/NVC/... (faster CI performance?)
  * Check if VUnit can now do NVC coverage
  * Switch to surfer viewer
* [ ] Remove PSI lib porting guide
* [ ] Fix questasim tutorial to avoid the "\olo" prefix which is not compatible with some synthesis tools
  * Idea: Create separate "import sv" tutorial that imports all sources to "work"
* [ ] Split figures (PNG per figure with embedded drawio)
* [ ] Simplify RAM (VHDL-2008 related)
  * Shared function for initialization
  * Use unconstrained array type
* [ ] Move DSP elements to olo_dsp (separating olo_fix, olo_dsp and olo_video)

## Marketing

* Video on Associative Entities
* LinkedIn article to fixed point design
* Fixed point math video
* Environment setup video

## Non backward compatible changes
* Add N/M mode to strobe generator
  * Non backward compatible because the mode (equidistant, fractional, approximate) would now be string for a clean interface
* Remove to01() and to01x() - replaced by VHDL-2008 ieee functions
* Remove default widths from wconv and cc entities

## OKRs - H2/2025

* Become a multi member project
  * Have at least 3 regular contributors (with issues, fixes, code, reviews...)
    * rene, tiago, ...
  * Have at least 3 contributed entities
    * arb_wrr, ...
  * Answer PRs/Issues within 1 week
    * ongoing
* Enter DSP domain
  * Have ported at least 10 PSI Fix entities
    * not started
  * Have a fixed point RD 
    * not started
  * Find at least 2 channels (e.g. linked-in groups) to communicated
    * not started
* Growth
  * Support cologne chip
    * kit doone - rd todo
  * Have at least 1k GitHub stars
    * onging
  * At least 5 Reddit posts
    * introduction post
  * Found at least one financing source for 1k
    * paused


