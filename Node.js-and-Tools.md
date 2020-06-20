# Cli
* [execa](https://github.com/sindresorhus/execa) - This package improves child_process methods.
* [listr](https://github.com/SamVerschueren/listr) - nice for building an cli app. run parralel tasks

# Servers
* [Marble](https://github.com/marblejs/marble) - reactive express alternative!
# Monorepo

* [Lerna](https://lernajs.io/) 
* [OAO](https://www.npmjs.com/package/oao) Yarn compatible 

# NPM
* [Verdaccio](https://github.com/verdaccio/verdaccio) Private NPM registry

## Commands

### List config

```sh
npm config ls -l
```

### Install React with a few strokes

```
yarn add react{-dom}
```

# Webpack

* [Webpack Chain](https://www.npmjs.com/package/webpack-chain)

# Grunt.js tasks

* [time-grunt](https://github.com/sindresorhus/time-grunt) for visualization of time execution of the grunt tasks in project
* [load-grunt-tasks](https://github.com/sindresorhus/load-grunt-tasks) for loading all grunt tasks from Package.json at once

## Markdown multitask
Options
```javascript
md: {
	pages: {
		files: [{
			src: 'src/pages/*.md',
			dest: 'dist/pages'
		}]
	}

}
```
Task
```javascript
grunt.registerMultiTask('md', 'Convert markdown files to html', function() {
	var process = this.data.process;
	this.files.forEach(function(file) {
		grunt.file.mkdir(file.dest);

		file.src.filter(function(filepath) {
			grunt.log.writeln('file: ' + filepath);
			// Remove nonexistent files
			if (!grunt.file.exists(filepath)) {
				grunt.log.warn('Source file "' + filepath + '" not found.');
				return false;
			} else {
				return true;
			}
		}).forEach(function(filepath) {
			var content = grunt.file.read(filepath);
			var htmlContent = md.toHTML(content);
			if (process) {
				htmlContent = process(filepath, htmlContent);
			}
			var basenameWithoutExt = path.basename(filepath, path.extname(filepath));
			grunt.file.write(path.join(file.dest, basenameWithoutExt) + '.html', htmlContent);
		});

	});
});
```

# NPM

* [NPM Check Updates](https://github.com/tjunnone/npm-check-updates) - for updating package.json
* [NVM Windows](https://github.com/coreybutler/nvm-windows) - great tool to managing different versions of Node.js on your computer
* [Linklocal](https://www.npmjs.com/package/linklocal) - for symlink of NPM dependency for local development
* [Tips for Local Developing of React Modules with Babel and Webpack](https://medium.com/@bmihelac/tips-for-local-developing-of-react-modules-with-babel-and-webpack-51f9c2f0477#.yovqcr68m)
* [npx](https://github.com/zkat/npx) - runs local binary from NPM project