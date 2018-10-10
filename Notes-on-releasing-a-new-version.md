Capturing some notes about generating a Swift SDK release here for the benefit of anyone that needs to do it in the future.

Some things that need to be done, roughly in the order they should happen:

- [ ] Starting on the `develop` branch, start a new side branch
  ```
  git checkout -b release-x
  ```
- [ ] Regenerate the SDK using the [Swift generation wiki](https://github.ibm.com/MIL/watson-swagger-codegen/wiki/Demo-of-Swift-SDK-generation)
- [ ] Perform the required post-generation changes (AKA hand-edits) using the [Swift post-generation wiki](https://github.ibm.com/MIL/watson-swagger-codegen/wiki/Swift-Post-Generation-Notes)
- [ ] **Important**: Commit one change/update at a time using [commitizen](https://github.com/commitizen/cz-cli). In the "Scope" field, specify the service being updated, if applicable (`AssistantV2`, `LanguageTranslatorV3`, etc). This is important so that the automated release process (done by [semantic-release](https://github.com/semantic-release/semantic-release)) can automatically update the CHANGELOG and release notes with all of the changes that are being made in this release.
- [ ] Run the tests for all updated services and make sure all are passing. Update tests as needed.
- [ ] Assess coverage. Add new tests as needed.
- [ ] Test on Linux (see [[Running-Swift-Linux-Tests-on-Mac]]). Update / add tests as needed.
  - [ ] Make sure the allTests array contains all the tests -- this is still manual
- [ ] Update version-dates in tests to target date for release
  ```
  find Tests -type f -name '*.swift' | while read f; do sed -e 's/let version = "[0-9-]*"/let version = "2018-07-16"/' -i '' $f; done 
  ```
- [ ] Create a PR for the new release
  - [ ] PR description should include the git commit hash for API definitions and SDK generator
- [ ] When tests pass and PR review is complete, merge PR to the `develop` branch
- [ ] **Rebase** the `develop` branch onto `master`. Develop should always be ahead, not behind, master.
- [ ] Wait for the Travis build on master to finish, and verify everything succeeded (including all deploy steps)
- [ ] Create and publish coverage report?

