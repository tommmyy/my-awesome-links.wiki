# Setup for Sublime 
Favorite packages, shortcuts and more in Sublime Text 3 editor.

## Shortcuts
- `alt-shift-w` Wrap text by HTML tag
- `ctrl-shift-p`  List of all actions and shortcuts
- `ctrl-p`  List of all files
- `ctrl-k, ctrl-b` Show/hide sidebar
- `ctrl-shift-h`  Format (HTML/CSS/JS Beautify)
- `ctrl-/` Toggle comments

## Packages
- FileSync
- SassBeautify
- PrettyJSON
- Trailing Spaces
- HTML/CSS/JS Beautify
  * needs nodeJS
- Sublime Linter
  * needs jshint
- EditorConfig
- [TernJS](https://github.com/ternjs/tern_for_sublime)

## Excluding Files from Project

```
{
  [...]
	"folder_exclude_patterns":
	[
		".svn",
		".git",
		".hg",
		"CVS",
		"target"
	]
	[...]
}
```