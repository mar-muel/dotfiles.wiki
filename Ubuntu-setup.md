# Ubuntu setup

## Create keypairs
```
ssh-keygen -t rsa -b 4096 -C "<email>"
```

## Vim
1) Install vundle
```
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```
2) Open vim and run `:PluginInstall`

## Dotfiles
1) Clone this repo
```
git clone https://github.com/mar-muel/dotfiles.git
```
2) Copy over dotfiles
```
source ~/dotfiles/set_ubuntu.sh
```
3) `source ~/.bashrc`