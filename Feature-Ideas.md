# Priority Features

Those are features to be targeted in the next release(s).

* [ ] Store efinity tutorial projets (allows building from command-line)
* [x] Add NVC simulator compatibility (PR existing - contributed)
* [x] Modelsim tool integration (vcom script, script to add files to modelsim project)
* [ ] Add "Full CI" action (doing GHDL + NVC, later on also vivado compilations and the like)
* [ ] Integrate linting (contribution ongoing)

# Ideas

## Entities

* Pulse Shaper (fixed/min duration, hold-off time)
* Fully AXI slave 
  * Shall it be sync (AXI / user clock the same) or async (different clocks)?
* PWM (symmetric/asymmetric, supporting synchronous current measurement)
* Packet FIFO (allow drop on write, skip/repeat on read)
* Hash Map
* Gearbox (N:M not N:1 or 1:N with changes)

## Tooling/Infrastructure

* Dedicated runner PC
  * Allows fixed installation of Vivado/Quartus/Efinity/Modelsim
* Test synthesis for each entity [bloked: runner PC] 
* Move VCs/TBs to olo library (allows using VCs in other projets)


## Marketing

* Introductory Video
* Educational videos on different topics
* Blog articles 

