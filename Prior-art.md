Some notes about some other JS dependency managers, and how they did not match the design goals for volo.

* [npm](#npm)
* [cpm](#cpm)
* [bpm](#bpm)

## [npm](#npm) <a name="npm"></a>

[npm](http://npmjs.org/) is driven by Node's needs, and the way its module system and ID-to-path resolution is set up, which do not map well to web-based module loading. Specifically:

* npm does not handle single JS file dependencies well.
* npm's use of node_modules, support for global installs does not translate well to browser-based module loading.
* uses a custom registry instead of leveraging GitHub. In particular, this can lead to differing names between the GitHub repo for a project and the npm package name. UglifyJS -> uglify-js being one example

Web-based projects are typically simpler than an node project. Web projects have different IO lookup rules (only one IO lookup), which leads to optimal project and library conventions that are different that node/npm projects. In particular, single JS file installs should just be placed in the root scripts directory. 

It is common for web projects to check in their dependencies once installed, and not have compiled artifacts to deal with.

It is desirable to be able to point to existing URL locations for builds of single JS files. This is possible in volo via a volo.url property in the package.json.

It may be the case that some of the things that volo optimizes for web projects could be integrated into npm. Hopefully by making sure the browser-based dependency management is solved well without needing to compromise to meet Node's needs will help better inform any unification effort.

## [cpm](#cpm) <a name="cpm"></a>

[cpm](https://github.com/kriszyp/cpm) informed some of volo's initial development. It was not used because:

* A simpler, one file install was desirable.
* It uses a custom registry instead of GitHub.

It is hopeful that some work could be reused or coordinated with cpm. In particular, agreeing on common package.json properties, project layouts and idioms.

## [bpm](#bpm) <a name="bpm"></a>

x

