* [ ] Run claude doc checker (on _develop_)
* [ ] Prepare release branch
* [ ] Check en_cl_fix submodule reference
  * Check if enlcustra/en_cl_fix contains updates and merge
* [ ] Check clean Git History
  * If not, clean-up history by rebasing
* [ ] Update release notes
* [ ] Release en_cl_fix (if changed)
  * Set tag open-logic-x.y.z 
* [ ] Update Fusesoc Corefiles (run tools/fusesoc/UpdateCoreFiles.py --version=x.y.z --cl-fix-version=x.y.z
* [ ] Update Compile Order (run python3 sim/run.py --compile_list)
* [ ] Push (commit message: DOC: update files for release)
* [ ] Create PR
  * Review coverage report
  * Review RD builds
* [ ] Merge to main (on GitHub through PR), commit message *RELEASE: x.y.z*
  * NO SQUASH!
* [ ] Set Tag *x.y.z*
* [ ] Create release (on github, from tag)
* [ ] Test fusesoc build 
    * local: cd and run .github/workflows/scripts/test_fusesoc.sh x.y.z
    * aws: trigger FuseSoC Tests workflow manually (after all releases are created)
* [ ] Review results of github actions triggered by the release/merge
* [ ] Update fusesoc library (https://github.com/fusesoc/fusesoc-cores)
