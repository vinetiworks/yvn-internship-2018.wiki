### iTerm
[iTerm download](https://iterm2.com/downloads/stable/latest)
 
### Homebrew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Redis  
```
brew install redis
brew services start redis
```

### Postgresql
```
brew install postgresql  
brew services start postgresql    
createdb
```

## Customize and Configure Bash Profile
```
brew install git
brew install bash-completion
brew install graphviz
```

### Add the following line to your ~/.bash_profile
```
if [ -f $(brew --prefix)/etc/bash_completion ]; then
  . $(brew --prefix)/etc/bash_completion
fi
```

### Download nvm and node

```
$ brew install nvm
$ mkdir ~/.nvm
```

add to your `~/.bash_profile`:

```
# NVM
export NVM_DIR="$HOME/.nvm"
. "/usr/local/opt/nvm/nvm.sh"
```

```
$ nvm install v7.10.0 && nvm use 7.10.0 && nvm alias default 7.10.0
$ npm install gulp -g
```

## Set up your Ruby
```
brew install rbenv
rbenv install 2.4.2
```

```
rbenv init
```

add to your ~/.bash_profile:
```
eval "$(rbenv init -)"
```

```
rbenv shell 2.4.2
rbenv global 2.4.2
```

### Install React Dev Tools
Go to [React Dev Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) to download React Dev Tools for front end debugging.

### Install IDE
Go to [VS Code](https://code.visualstudio.com/) to download the IDE.
