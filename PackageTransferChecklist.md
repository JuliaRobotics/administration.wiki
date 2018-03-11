# Transferring a package to JuliaRobotics

- [ ] In Github, go to Settings -> Transfer ownership and transfer the repo to JuliaRobotics
- [ ] Make sure Travis CI recognizes the new URL:
  - [ ] Go to <https://travis-ci.org/profile/JuliaRobotics>. You may need to click "sync account" to see the new repo
  - [ ] If Travis CI was already enabled, you may need to disable and re-enable it to be sure Travis notices the URL change
- [ ] Edit your travis/appveyor/codecov/ect. badges in your package's readme
- [ ] Enable attobot by going to <https://github.com/integration/attobot> and clicking "Configure", selecting JuliaRobotics, add your repo to the list of enabled repositories, and then click "Save"
- [ ] Enable femtocleaner at <https://github.com/integration/femtocleaner>
- [ ] Create a pull request to <https://github.com/julialang/metadata.jl> updating your package URL
