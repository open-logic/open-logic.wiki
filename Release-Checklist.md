* [ ] Prepare release branch
* [ ] Check en_cl_fix submodule reference
  * Check if enlcustra/en_cl_fix contains updates and merge
  * Set tag _open-logic-x.y.z_
* [ ] Check clean Git History
  * If not, clean-up history by rebasing
* [ ] Run coverage simulations locally -> Check 100% coverage
* [ ] Test tutorial builds: 
  * Start Microchip deamons
  * cd and run .github/workflows/rd_builds.sh
* [ ] Update release notes
* [ ] Update Fusesoc Corefiles (run tools/fusesoc/UpdateCoreFiles.py --version x.y.z)
* [ ] Push (commit message: DOC: update files for release)
* [ ] Merge to main (on GitHub through PR), commit message *RELEASE: x.y.z*
* [ ] Set Tag *x.y.z*
* [ ] Create release (on github, from tag)
* [ ] Update badges (includes a coverage simulation) - on the tagged commit
* [ ] Test fusesoc build 
    * cd and run .github/workflows/test_fusesoc.sh x.y.z
* [ ] Update fusesoc library (https://github.com/fusesoc/fusesoc-cores)