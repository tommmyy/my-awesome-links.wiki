# Managing programs

* [Homebrew](https://brew.sh)
* [Homebrew Cask](https://caskroom.github.io/) 

Install both:
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew tap caskroom/cask
brew tap caskroom/versions
```

# Misc

* Nano - Minimalistic text editor 
  - Already installed
  - `nano`
* [MC Edit](www.mcedit.net/) - Norton Commander-like editor
  - `brew install mc` and write `mc`
* [tree](http://mama.indstate.edu/users/ice/tree)
  - ignoring files `tree -I 'test*|docs|bin|lib'`

# Oh-my-zsh setup
* [Pure](https://github.com/sindresorhus/pure)
* [Droid Sans Mono](https://www.fontsquirrel.com/fonts/droid-sans-mono)
* [Tommorow Night Blue](https://github.com/twokul/oh-my-zsh/blob/master/code-themes/Tomorrow%20Night%20Bright.itermcolors)

# Shortcuts
- `cmd+^` - visual focus on the cursor in iterm
- `Cmd+Ctrl+Shift+4` - to copy part of your screen right to your clipboard
- `Cmd+backspace` - delete everything before cursor on the same line
- `ctrl+k` - delete everything after cursor on the same line
- `ctrl+t` - switch the characters
- `ctrl+cmd+space` - character view - 😀😃😇😇😇😍

# Shell
* [How can I replace a string in a file(s)?](https://unix.stackexchange.com/questions/112023/how-can-i-replace-a-string-in-a-files)
  - warning on MacOS in `sed` command use `-i '' -e` instead of plain `-i`

## Find

* [Exclude or ignore files](https://www.cyberciti.biz/faq/find-command-exclude-ignore-files/) - great explanation

### Find files with *.json or *.js postfix (case insensitive)

```sh
find . -type f \( -iname "*.json" -or -iname "*.js" \)
```
 ### Ignore node_modules dir

```sh
find . -type f \( -iname "*.json" -or -iname "*.js" \) '!'  -path "**/node_modules/**" 
```

## Find and replace with Sed

```sh
 find . -type f \( -iname "package.json" -or -iname "*.js" \) '!' -path "**/node_modules/**" -exec sed -i '' -e 's/foo/bar/g' {} +
```

# Ack
* https://beyondgrep.com - Official site
* [Why Ack?](https://www.youtube.com/watch?v=sKmyl5D8Da8) - 5 min youtube video
* https://github.com/mileszs/ack.vim
