```
git config --global user.email "antkowiak.tim@gmail.com"
git config --global user.name "Tim Antkowiak"
git init
git remote add origin git@github.com:tim-antkowiak/dotfiles.git
git fetch
git reset origin/master
git branch --set-upstream-to=origin/master master
```
