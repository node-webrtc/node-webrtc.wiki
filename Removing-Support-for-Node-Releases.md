What is "Support"
=================

"Support" for a particular Node release means

* node-webrtc builds against the particular release, and
* node-webrtc ships binaries for the particular release.

When to Remove Support for a Node Release
=========================================

We should remove support for a Node release when it enters End-of-life (EOL).

How to Remove Support for a Node Release
========================================

1\. Update CI
-------------

Travis CI, CircleCI, and AppVeyor should all be updated to remove the Node release. The files in question are

* [.travis.yml](https://github.com/js-platform/node-webrtc/blob/develop/.travis.yml),
* [.circleci/config.yml](https://github.com/js-platform/node-webrtc/blob/develop/.circleci/config.yml), and 
* [appveyor.yml](https://github.com/js-platform/node-webrtc/blob/develop/appveyor.yml).

2\. Update `engines` in package.json
------------------------------------

See the NPM documentation on [`engines`](https://docs.npmjs.com/files/package.json#engines). It should list supported Node releases only.

3\. Update CHANGELOG.md and Release
-----------------------------------

Removing support for a Node release is a breaking change; therefore, list it in CHANGELOG.md and release a new *major* version.