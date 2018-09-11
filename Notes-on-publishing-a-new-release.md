Capturing some notes about generating a Swift SDK release here for the benefit of anyone that needs to do it in the future.

Some things that need to be done, roughly in the order they should happen:

- [ ] Determine the version of api-definitions to use for generation. Record git hash.
- [ ] Determine the version of watson-swagger-codegen to use for generation. Record git hash.
- [ ] Branch SDK from current master using release name as branch name.
  ```
  git checkout -b v0.30
  ```
- [ ] Regenerate the SDK for all the services.
  - [ ] git add any new models
  - [ ] commit generated code
- [ ] Update the xcodeproj for any new files
  - [ ] Left-click > sort by name in Models folders
- [ ] Reapply / perform the post-generation changes as documented in the SDK generator Wiki
  ```
  git show <hash of last hand-edit commit> | patch -p 1 —dry-run
  ```
  - [ ] Update the post-generation changes documentation as needed
- [ ] Run the tests and make sure all are passing. Update tests as needed
- [ ] Assess coverage. Add new tests as needed
- [ ] Test on Linux (see [[Running-Swift-Linux-Tests-on-Mac]]). Update / add tests as needed
  - [ ] Make sure the allTests array contains all the tests -- this is still manual
- [ ] Update version-dates in tests to target date for release
  ```
  find Tests -type f -name '*.swift' | while read f; do sed -e 's/let version = "[0-9-]*"/let version = "2018-07-16"/' -i '' $f; done 
  ```
- [ ] Update Readme
- [ ] Update CHANGELOG.md
- [ ] Update version ids throughout (bump version?)
  - [ ] README.md
  - [ ] Source/RestKit/RestRequest.swift
- [ ] Build docs and commit the updates to the `gh-pages` branch
    ```
    Scripts/generate-documentation.sh
    git checkout gh-pages
    cp -r gh-pages/* .
    rm -rf gh-pages/
    git clean -df
    git add .
    git commit
    ```
- [ ] Create a PR for the new release
  - [ ] PR description should include the hash for API definitions and SDK generator
- [ ] When tests pass and PR review is complete, merge PR to the `develop` branch
- [ ] Tag master commit with release id (Swift convention is to use lightweight tags) & push tag to github
   ```
   git tag <release-id>
   git push --tags
   ```
- [ ] Release to Cocoapods, update version numbers, and build the binaries for Carthage download
    ```
    Scripts/release.sh
    ```
- [ ] Merge/rebase the `develop` branch into `master`
- [ ] Create Release in GitHub repo.
  - [ ] Copy text from Changelog into the description.
  - [ ] Attach the `WatsonDeveloperCloud.framework.zip` built above to the release.
- [ ] Publish the release.
- [ ] Create and publish coverage report?

