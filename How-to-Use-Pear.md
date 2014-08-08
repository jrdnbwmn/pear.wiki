You can use Pear however you want (cut out pieces, rearrange, change the code, whatever), but we thought it was important to document how it was built and intended to be used. We'll take it by folders:

### Root Directory
The following things in the root folder provide information or are important for the GitHub repo and aren't part of the main codebase:

- .gitignore
- CONTRIBUTING.md
- LICENSE.md
- README.md
- bower.json

Once you take out those things, you have the `dist` and `src` directories, as well as these files:

- `gulpfile.js` and `package.json`, which are part of the [Gulp](http://gulpjs.com/) template. Run `npm install` in the command line to download the `node_modules` folder and get started using Gulp to process HTML, Sass, Javascript, and images and to automatically reload your preview (also provided through Gulp) when you save changes.
- [humans.txt](http://humanstxt.org/) and [robots.txt](http://www.robotstxt.org/) files – templates for those files.

### src Directory
This is where you'll do most of the actual development work. The changes you make here will then be processed automatically through Gulp (if you have it running) and the resulting files will be placed in the `dist` directory. Here we have four sections:

- `html`: Any HTML files you're working on for your project.
- `scss`: Further divided according to Pear's design system/OOCSS – `blocks`, `components`, `elements`, and `skins`. Also includes a `utilities` folder (tools for helping with coding) and an `extensions` folder where the Sass for Pear's extensions (Sink and Cobbler) are placed.
- `js`: Your main Javascript files and a folder named `vendor` for any outside Javascript plugins
- `images`: All the images for your project, divided into raster and vector so that Gulp knows what to do with each one.

### dist Directory
This folder is where the final, production–ready files are automatically placed after you've made changes to them in the `src` folder and they've been processed by Gulp.