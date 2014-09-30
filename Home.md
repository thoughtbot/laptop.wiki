Put your personal customizations in `~/.laptop.local`.
For example, your `~/.laptop.local` might look like this:

    #!/bin/sh

    brew tap caskroom/cask
    brew install brew-cask

    brew cask install dropbox
    brew cask install google-chrome
    brew cask install rdio

You should write your customizations such that they can be run safely more than
once. See the `mac` and `linux` scripts for examples.

Community Customizations
========================

Name | Description
---- | -----------
[git_clone_or_pull](https://gist.github.com/gtramontina/34fd3223ff754f13df56) | Useful to clone (if first time) or pull updates
[brew cask](https://gist.github.com/gtramontina/9579ff54a232dc283282) | Adds `brew cask` taps
[brew_cask_install](https://gist.github.com/gtramontina/920778416819e755e2ff) | Helper function, ala `brew_install_or_upgrade`, for `brew cask`. It requires `brew cask` taps