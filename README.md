# dot-files
place for useful dot files and other configs.

If you just need a one-off file, get the raw file's url and curl it, e.g. 
    
    $ curl -o .bashrc https://raw.githubusercontent.com/yufengg/dot-files/master/bashrc

## Homebrew, virtualenv, and python/pip configs 
These are based the following two posts, which worked as of Jan 2016:

https://hackercodex.com/guide/mac-osx-mavericks-10.9-configuration/

https://hackercodex.com/guide/python-development-environment-on-mac-osx/

## uv for Python env management
Install: https://docs.astral.sh/uv/getting-started/installation/#homebrew

    brew install uv

Usage guide: https://docs.astral.sh/uv/getting-started/features/

## pyenv for Python 3 environment management
This was especially useful for doing Anaconda and pip together, as pyenv was able to manage the whole thing from the top. In particular, having the environments triggered automatically based on what directory I was in, was great. 

Copied from http://fgimian.github.io/blog/2014/04/20/better-python-version-and-environment-management-with-pyenv/

### Installation

pyenv docs: https://github.com/pyenv/pyenv#homebrew-in-macos

Homebrew installation: https://brew.sh/
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

#### MAC

    brew install pyenv

Add bash stuff

    echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
    echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
    echo 'eval "$(pyenv init -)"' >> ~/.bash_profile

restart shell

    exec "$SHELL"

#### LINUX

Install and set up using the following commands: 

    sudo apt-get install curl git-core gcc make zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev libssl-dev
    curl -L https://raw.github.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
    
    # the sed invocation inserts the lines at the start of the file
    # after any initial comment lines
    sed -Ei -e '/^([^#]|$)/ {a \
    export PYENV_ROOT="$HOME/.pyenv"
    a \
    export PATH="$PYENV_ROOT/bin:$PATH"
    a \
    ' -e ':a' -e '$!{n;ba};}' ~/.profile
    echo 'eval "$(pyenv init --path)"' >>~/.profile

    echo 'eval "$(pyenv init -)"
    eval "$(pyenv virtualenv-init -)"
    export PYENV_VIRTUALENV_DISABLE_PROMPT=1' >> ~/.bashrc

    source ~/.profile
    
### Configuation and usage

Once installed, list python versions via `pyenv install -l`

To install a particular version (make it available for envs), `pyenv install <version>`, e.g. `pyenv install 3.10.4`

Install pyenv-virtualenv (might not be necessary if the above worked)

    git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv
    
    echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile
    
    exec "$SHELL"

Virtualenvs: Create, list, show current, activate, deactive, and delete

    pyenv virtualenv <env name>
    pyenv versions
    pyenv version
    pyenv activate <env name>
    pyenv deactivate
    pyenv uninstall <env or version>
   
Set the local (directory) pyenv: `pyenv local <version or env name>`

Set the global python version/env: `pyenv global <version or env name>`

https://github.com/yyuu/pyenv

https://github.com/yyuu/pyenv-virtualenv

## Get byobu
http://byobu.org/ 

`brew install byobu`

## Install gcloud / Google Cloud SDK
https://cloud.google.com/sdk/docs/install

## (no longer valid until Karabiner updates) Karabiner private.xml
Load this file in for the private.xml for Karabiner for some useful custom bindings.

keycodes: https://github.com/tekezo/Karabiner/blob/master/src/bridge/generator/keycode/data/KeyCode.data

modifier keys: https://github.com/tekezo/Karabiner/blob/version_10.1.0/src/bridge/generator/keycode/data/ModifierFlag.data

## Setup SSH keys for GitHub
https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/

## Ei-kana
I've been using https://ei-kana.appspot.com/ to map global shortcuts. It doesn't know the difference between left and right cmd, so I use ctrl + vim-bindings on the right, and ctrl+WASD on the left. I also bound cmd+j to the ~. Might do fn+j instead.
Disable Secure Keyboard Entry on iTerm2 in order to make this work in iTerm2.

## Karabiner Elements
A more robust option with a lot more functionality. 
For just mapping ctrl+hjkl to vim arrows, this does the trick:
https://ke-complex-modifications.pqrs.org/?rule=json%2Fctrl_plus_hjkl_to_arrow_keys.json

## LinearMouse

    brew install --cask linearmouse

* Set up some OSX desktop swiping movements. Can combo right-click with scroll, middle-click with scroll, even fwd button with scroll, to map to things like swipe between desktops.
* Recommend using right-left click and left-right click to switch browser tabs (via opt+cmd+arrow).

https://linearmouse.app/en/

https://github.com/linearmouse/linearmouse

## Logitech mouse configs
Has settings for sensitivity and remapping left and right scroll to nav screens on OSX, and to map the middle thumb to mission control, and swaps back and forward thumb buttons

## git configuration
Run this to make your private email not be exposed on your commits.
See [here](https://github.com/settings/emails) about keeping your email private on the github web client.
See [here](https://help.github.com/articles/setting-your-commit-email-address-in-git/) about setting your email address on the commandline git client.

`git config --global user.email "yufengg@users.noreply.github.com"`
