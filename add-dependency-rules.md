These are the rules `[volo add](https://github.com/volojs/volo/blob/master/volo/add/doc.md)` uses to know what to keep from a bundle it installs. volo can also handle single JS file installs, but that installation is fairly straightfrward. 

`add` currently does not trace nested dependencies. It would be good to support this, but declaring dependencies needs to be sorted out in a way that works for GitHub identifiers. I think it would work similar to how volo.mappings in the package.json is described below.

The logic is a bit involved because it was targeted at working for github repos that exist today, to show the usefulness of this kind of tool, and then hopefully encourage more standardized project layouts. These tools allow adding underscore, backbone and dojo to a project. jquery can also be added, but only because of an [`overrides` section in the config](https://github.com/volojs/volo/blob/master/volo/volo/config.js#L34) that specifies what to do for the `jquery/jquery` dependency.

The rules below assume a `volo.js add target` is done, where the installed bundle has a name of **target**. By default, **target** is a GitHub identifier, either `user/repo` or `user/repo/tag`. If just `user/repo` is used, then the github API is used to find the latest version tag (or master if no version tags).  The target can also be:

* symlink:path/to/symlink/target
* a/local/path (path existence is checked first, if it does not exist, then it is assumed to be a GitHub identifier). If a local path is specified, then that directory is copied and treated as an unpacked directory from a tar.gz file.
* http(s)://some.domain.com/path/to/target.tar.gz

GitHub IDs are converted to an URL that points to a tar.gz file for that user/repo/tag combination.

If the `add` command either specifies `-amd` or it happens from a directory that has a package.json with:

```javascript
"amd": {
    "baseUrl": "path/to/baseUrl"
}
```

then it will do the **if AMD** actions mentioned below.

`add` looks for the following directories, from the current working directory, and will use them as the parent directory for **target** (listed in order of preference):

* package.json's `amd.baseUrl` directory
* js/
* scripts/
* current working directory.

The directory chosen is called **parentDir** below.

> Still TODO:
> 
> After install, update the package.json's `volo.mappings` config to have an entry in it
> that specifies the target name and the ID for the dependency. The ID for GitHub will be
> the final user/repo/tag name used. Otherwise it is the value passed to `add`. Example:
>     "underscore": "documentcloud/underscore/1.2.3"

## From symlink <a name="symlink"></a>

Just creates the symlink at `parentDir/target`.

**if AMD**: If there is a `main` property in `parenDir/target/package.json`, an adapter module at `parentDir/target.js`. is created, that simply return the main module:

```javascript
define(['./targetDir/mainValue'], function (main) {
    return main;
});
```

By doing this, there is no need to specify a configuration for the AMD loader, it just finds all the modules by convention.

## From a .tar.gz bundle <a name="bundle"></a>

volo unpacks the tar.gz file in a temporary directory. It looks in the directory and applies the following rules in this order:

* if: there is a package.json file or just one .js file at the top level and it has a /*package.json */comment, and **if**: there is a "main" property, read it.
    * Parse the file for AMD, then CommonJS, dependencies
        * if: there are dependencies that are relative (start with "./"), then keep the whole directory.
        * else: just grab the "main" JS file and use that as the target.
* else:
    * if: there is only one JS file in the directory, use that one file as the target.
    * else: if there was a .js file that had the /*package.json*/ comment use that as the target.

Once the final target is chosen:

* if: the target is a directory:
    * Remove a [configurable list](https://github.com/volojs/volo/blob/master/volo/volo/config.js#L41) of directories and files from target. Currently it removes:
        * .gitignore
        * test
        * tests
        * doc
        * docs
        * example
        * examples
        * demo
        * demos
    * **if AMD**: create an adapter module as mentioned in the [From symlink](#symlink) section.
* else: copy the single target file to the `parentDir`.

Once the target is in its final destination, **only if AMD**, then JS files are converted to AMD:

* target is scanned for CommonJS/Node module usage. If it is a CommonJS/Node module it is wrapped in define(). If __dirname or __filename are used, values for those variables are generated.
* else: if not a CJS/Node module, wrap in define call. If `depends` and `exports` are passed on the command line, use those in the conversion. Those are the same options that can be passed to the [amdify](https://github.com/volojs/volo/blob/master/volo/amdify/doc.md) volo command.
