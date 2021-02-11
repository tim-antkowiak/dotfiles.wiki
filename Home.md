First install private key or add key to ssh agent.
```
git init
git remote add origin git@github.com:tim-antkowiak/dotfiles.git
git fetch
git reset origin/master --hard
git branch --set-upstream-to=origin/master master
. .bashrc
```