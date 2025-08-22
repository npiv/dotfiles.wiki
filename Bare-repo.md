```
git init --bare $HOME/.myconf
alias config='/usr/bin/git --git-dir=$HOME/.myconf/ --work-tree=$HOME'
config config status.showUntrackedFiles no
```

`git clone --separate-git-dir=~/.myconf /path/to/repo ~`

https://news.ycombinator.com/item?id=11070797

