# Priority Features

Those are features to be targeted in the next release(s).

* [ ] NVC Coverate Simulation - ongoing but blocked
  - Change required because data-file in different location with VUnit dev10
  - Test again with NVC 1.22
* [x] Real to Complex Mixer
* [x] complex to real mixer
* [x] Moving Average
* [ ] FIR Serial
* [ ] FIR Parallel
* [ ] FIR Semi-Parallel
* [x] Quantize all olo_fix inputs in python


# Ongoing by Contributors
* Hash Table
* Fault Tolerant SP RAM

# Ideas

## Entities

* [ ] Deficit RR arbiter (contribution rene)
* Macc Chain mapping two 16x16 mults to one agilex DSP slice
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
* Change generics for _olo_fix_madd_ to describe the operation as string "(A+C)xB+D" instead of having a number of separate generics
* Remove the one needless pipeline stage from _olo_fix_cplx_mult_ (3 mulitplier option)
* Split olo_fix int olo_dsp and olo_fix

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


