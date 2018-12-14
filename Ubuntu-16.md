# Setting up stuff on a Ubuntu 16

## Add sudo user (assuming in root)
1. `adduser _username_`
2. `usermod -aG sudo _username_`


## Install environment
1. Sometimes this is needed:
`sudo apt-get update && sudo apt-get upgrade`
2. `sudo apt-get install vim git htop tmux -y`
3. `git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim`
4. add `.vimrc` file
5. open vim, `:PluginInstall`


## Rsync with single output progress (even with many files)
`rsync -a --info=progress2 <source> <target>`

## UTF-8 compatibility
add to `/etc/environment`
```
LC_ALL="en_US.UTF-8"
```