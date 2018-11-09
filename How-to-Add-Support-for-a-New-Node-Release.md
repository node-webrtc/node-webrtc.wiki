By "support", we mean

1. node-webrtc builds against a particular Node release, and
2. We ship binaries for a particular Node release.

1\. Update CI
=============

Travis CI, CircleCI, and AppVeyor should all be updated to build against the new Node release. The files in question are

* [.travis.yml](https://github.com/js-platform/node-webrtc/blob/develop/.travis.yml),
* [.circleci/config.yml](https://github.com/js-platform/node-webrtc/blob/develop/.circleci/config.yml), and 
* [appveyor.yml](https://github.com/js-platform/node-webrtc/blob/develop/appveyor.yml)

2\. Build and Fix Any Problems
==============================

Self-explanatory&hellip;

3\. Update `engines` in package.json
====================================

See the NPM documentation on [`engines`](https://docs.npmjs.com/files/package.json#engines). It should list supported Node releases.

4\. Update `CHANGELOG.md` and Release
=====================================

Support for a new Node release is a new feature; therefore, list it in `CHANGELOG.md` and release. Follow the instructions in [How to Release](https://github.com/js-platform/node-webrtc/wiki/How-to-Release).