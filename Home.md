Welcome to the eslint-config wiki!

Instruction for updating this package:

Before sending to review please make sure updated package will continue to work on existing sources.
Cited directly from https://github.com/OpusCapita/eslint-config/pull/10#pullrequestreview-684071986

How it can be done:

* clone this repo into directory eslint-config, checkout your branch, `npm install`
* clone repository which uses this eslint-config. Good candidates are https://github.com/OpusCapita/react-crudeditor and https://github.com/OpusCapita/filemanager. Here's how to find more repositories which depend on eslint rules: https://github.com/search?q=org%3AOpusCapita+eslint-config-opuscapita&type=code. For example, clone repository https://github.com/OpusCapita/react-crudeditor into directory react-crudeditor, do `npm install` there
* go to eslint-config directory, execute command `npm link`
  * `npm link` should be executed as root and preferably in node:8 - one could try `docker run -v $PWD:/home/node -it node:8 npm link` to get this done
* go to react-crudeditor directory, execute command `npm link eslint-config-opuscapita`. Now react-crudeditor will use you local copy of eslint-config instead of the one hosted on NpmJS website.
* in react-crudeditor execute npm run lint - it fails with errors which point to a problem in eslint rules configuration. If you want to proceed with PR please make sure at least 5 repositories which use these rules can pass `npm run lint` without these errors.
* when done execute `npm unlink eslint-config-opuscapita` in react-crudeditor and `npm unlink` in eslint-config directories.