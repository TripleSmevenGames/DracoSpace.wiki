Here is the vscode settings I use for this project. To use these settings, in the root folder of the project, create a folder called `.vscode`. Inside, create a file called `settings.json` and insert this JSON object:

```
{
	"search.exclude": {
		"export/**/*.hx": true
	},
	"[haxe]": {
		"editor.formatOnSave": true,
		"editor.formatOnPaste": true,
		"editor.codeActionsOnSave": {
			"source.sortImports": true
		},
		"editor.insertSpaces": true,
    	"editor.tabSize": 2,
	},
	"haxe.enableExtendedIndentation": true
}
```
