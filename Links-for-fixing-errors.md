## Error by installing Node:

Install error: Profile not found. Tried ~/.bashrc, ~/.bash_profile, ~/.zshrc, and ~/.profile.

***

* [Solution](https://github.com/nvm-sh/nvm/issues/1837) 
* > touch ~/.bash_profile

## Error by installing MongoDB

brew command not found

***

* [Solution](https://brew.sh/index_nl) 
* Install homebrew so you can install anything Apple doesn't offer. 
* > /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Open dotfiles in your finder (MAC)

* [Solution](https://apple.stackexchange.com/questions/250638/how-to-reveal-dot-files-in-finder)
* > defaults write com.apple.finder AppleShowAllFiles YES
* > Then restart your Finder by holding down Option and control- or right-clicking on the Finder's icon in your Dock and choosing Relaunch Finder. 
* To revert this behavior, simply change the YES to NO in that defaults command.


***


## -bash: npm: command not found

* [Solution](https://stackoverflow.com/questions/32749549/npm-command-not-found-after-installing-node/37633932)
* Uninstall Node via brew: > brew uninstall node 
* Then download Node from https://nodejs.org/en/download/ and install.

