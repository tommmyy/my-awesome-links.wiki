# Books and tutorials
- https://en.wikibooks.org/wiki/LaTeX

# Online editors
- https://latexbase.com
- https://cs.sharelatex.com/

# Run in Vim
- `brew cask install` mactex (3Gb)
- Install Vim with `brew install vim --with-client-server`
- install [lervag/vimtex](https://github.com/lervag/vimtex)
- `.vimrc` 
  - add `let g:tex_flavor = 'latex'`
- `.zshrc`
  - add `alias vim="vim --servername VIM"`