* [ ] Prepare release branch
* [ ] Check clean Git History
  * If not, clean-up history by rebasing
* [ ] Run coverage simulations locally -> Check 100% coverage
* [ ] Test tutorial builds
  * [ ] Vivado VHDL
  * [ ] Vivado Verilog
  * [ ] Altera VHDL
  * [ ] Altera Verilog
  * [ ] Efinix VHDL
  * [ ] Efinix Verilog
  * [ ] Questa VHDL
  * [ ] Questa Verilog
  * [ ] Libero VHDL
  * [ ] Libero Verilog
* [ ] Update release notes
* [ ] Update Fusesoc Corefiles (run tools/fusesoc/UpdateCoreFiles.py --version x.y.z)
* [ ] Push (commit message: DOC: update files for release)
* [ ] Merge to main (on GitHub through PR), commit message *RELEASE: x.y.z*
* [ ] Set Tag *x.y.z*
* [ ] Test fusesoc build 
    * Create new fusesoc dir and add open-logic
    * [ ] fusesoc library add open-logic https://github.com/open-logic/open-logic
    * [ ] fusesoc run --tool vivado --target zybo_z7 open-logic:tutorials:vivado_tutorial:2.1.0
    * [ ] fusesoc run --tool quartus --target de0_cv open-logic:tutorials:quartus_tutorial:2.1.0
* [ ] Update badges (includes a coverage simulation) - on the tagged commit
* [ ] Create release (on github, from tag)
* [ ] Update fusesoc library (https://github.com/fusesoc/fusesoc-cores)