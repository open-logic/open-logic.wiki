* [ ] Prepare release branch
* [ ] Check en_cl_fix submodule reference
  * Check if enlcustra/en_cl_fix contains updates and merge
  * Set tag _open-logic-x.y.z_ (if changed)
  * Create release (if changed)
* [ ] Check clean Git History
  * If not, clean-up history by rebasing
* [ ] Update release notes
* [ ] Update Fusesoc Corefiles (run tools/fusesoc/UpdateCoreFiles.py --version=x.y.z --cl-fix-version=x.y.z
* [ ] Push (commit message: DOC: update files for release)
* [ ] Create PR
  * Review coverage report
  * Review RD builds
* [ ] Merge to main (on GitHub through PR), commit message *RELEASE: x.y.z*
* [ ] Set Tag *x.y.z*
* [ ] Create release (on github, from tag)
* [ ] Test fusesoc build 
    * cd and run .github/workflows/test_fusesoc.sh x.y.z
* [ ] Update fusesoc library (https://github.com/fusesoc/fusesoc-cores)
* [ ] Review results of github actions triggered by the release/merge