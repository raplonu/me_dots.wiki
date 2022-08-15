Welcome to the me_dots wiki!

https://www.ackama.com/what-we-think/the-best-way-to-store-your-dotfiles-a-bare-git-repository-explained/

```fish
function gitdot --wraps='git --git-dir=/home/jbernard/workspace/perso/me_dots.git/ --work-tree=/home/jbernard' --description 'alias gitdot git --git-dir=/home/jbernard/workspace/perso/me_dots.git/ --work-tree=/home/jbernard'
  git --git-dir=/home/jbernard/workspace/perso/me_dots.git/ --work-tree=/home/jbernard $argv; 
end
```

```bash
git clone --bare git@github.com:raplonu/me_dots.git workspace/perso/me_dots.git
gitdot config --local status.showUntrackedFiles no
gitdot checkout
```

