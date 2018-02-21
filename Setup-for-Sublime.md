# Setup for Sublime 
Favorite packages, shortcuts and more in Sublime Text 3 editor.

## Shortcuts
- `alt-shift-w` Wrap text by HTML tag
- `ctrl-shift-p`  List of all actions and shortcuts
- `ctrl-p`  List of all files
- `ctrl-k, ctrl-b` Show/hide sidebar
- `ctrl-shift-h`  Format (HTML/CSS/JS Beautify)
- `ctrl-/` Toggle comments

## Other
- [Leveraging Prettier-eslint in Sublime](http://slashwhatever.com/code/leveraging-prettier-eslint-sublime/)

## Packages
### [Emmet](https://packagecontrol.io/packages/Emmet) - HTML&CSS snippets using HAML

#### Basic Use Case
**From:**
(write)
`h1+(ul>li.item-$$$*3>a)` 
(hit tab)

**To:**
```html
<h1></h1>
<ul>
	<li class="item-001"><a href=""></a></li>
	<li class="item-002"><a href=""></a></li>
	<li class="item-003"><a href=""></a></li>
</ul>
```

#### Shortcuts
`tab` - haml to html
`ctrl+shift+g` - wrapping


### Others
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