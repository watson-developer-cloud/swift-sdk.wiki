Capturing some notes about generating a Swift SDK release here for the benefit of anyone that needs to do it in the future.

Some things that need to be done, roughly in the order they should happen:

- [ ] Regenerate the SDK for all the services.
  - [ ] Note the git hash of the API definitions version used
  - [ ] Note the git hash of the SDK generator used
- [ ] Reapply / perform the post-generation changes as documented in the SDK generator Wiki
  - [ ] Update the post-generation changes documentation as needed
- [ ] Run the tests and make sure all are passing. Update tests as needed
- [ ] Assess coverage. Add new tests as needed
- [ ] Test on Linux. Update / add tests as needed
  - [ ] Make sure the allTests array contains all the tests -- this is still manual
- [ ] Update Readme
- [ ] Update CHANGELOG.md
- [ ] Update version ids throughout (bump version?)
  - [ ] Source/RestKit/RestRequest.swift
- [ ] Build docs and commit the updates
    ```
    rm -rf docs/swift-api/
    Scripts/generate-documentation.sh
    ```
- [ ] Create a PR for the new release
  - [ ] PR description should include the hash for API definitions and SDK generator
- [ ] When tests pass and PR review is complete, merge PR to master
- [ ] Tag master commit with release id (Swift convention is to use lightweight tags) & push tag to github
   ```
   git tag <release-id>
   git push --tags
   ```
- [ ] Create Release in GitHub repo.  Copy text from Changelog into the description.
- [ ] Create a zip of the framework, source.zip, and source.tgz and attach to the release.
- [ ] Build binaries for Carthage download and push
    ```
    Scripts/generate-binaries.sh
    ```

