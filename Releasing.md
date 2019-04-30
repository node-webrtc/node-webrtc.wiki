How to Release node-webrtc
==========================

1\. Update package.json
-----------------------

Update the [package.json](https://github.com/js-platform/node-webrtc/blob/develop/package.json) version to match the version you intend to release. Usually, after a release, the version number should be incremented and suffixed with "-dev", so releasing simply requires removing the "-dev" suffix; however, since node-webrtc follows [SemVer](https://semver.org), you should

* Review any bug fixes included in the release,
* Review any new features included in the release, and
* Review any breaking changes included in the release.

Use this information to ensure the version number is correct.

### Breaking Changes

For node-webrtc, "breaking changes" aren't just API changes. Since we ship a native addon, we need to consider

* Changes to build scripts such that node-webrtc can no longer be built from source on previously-supported Node releases
* Changes to build tool requirements (for example, C++ compiler versions)
* Dropping support for pre-compiled binaries for older Node releases (for example, [due to an EOL](https://github.com/nodejs/Release))

2\. Update CHANGELOG.md
-----------------------

Update [CHANGELOG.md](https://github.com/js-platform/node-webrtc/blob/develop/CHANGELOG.md) to list all new features, bug fixes, and breaking changes included in the release. Reference GitHub issues or pull requests with their issue numbers where appropriate. If any of the "New Features", "Bug Fixes", or "Breaking Changes" subsections are empty, omit them. Refer to existing CHANGELOG.md entries and the following template for guidance.

```md
$VERSION
========

New Features
------------

- Added support for foo (#1)

Bug Fixes
---------

- Fixed bar (#2)
- Fixed baz (#3)

Breaking Changes
----------------

- Dropped support for Node 0.12
```

3\. Commit with "[publish binary]" in the Title
-----------------------------------------------

You should execute Steps 1—2 on a branch, open up a PR, and solicit feedback on the CHANGELOG.md. Once merged, push a commit with the title

```
[publish binary] wrtc@$VERSION
```

You can push an empty commit, too. For example,

```sh
git commit -m "[publish binary] wrtc@$VERSION" --allow-empty
git push origin
```

node-webrtc's [.travis.yml](https://github.com/js-platform/node-webrtc/blob/develop/.travis.yml) and [build-appveyor.bat](https://github.com/js-platform/node-webrtc/blob/develop/scripts/build-appveyor.bat) both include code that, upon detecting this message, will publish binaries to S3:

```
https://node-webrtc.s3.amazonaws.com/wrtc/v$VERSION/Release/node-$NODE_ABI-$PLATFORM-$ARCH.tar.gz
```

4\. Monitor the Build
---------------------

Binaries are only published on successful builds, and, since our integration tests are sometimes flaky, you may need to restart builds in order to publish the binaries. It is safe to do this, since [node-pre-gyp](https://github.com/mapbox/node-pre-gyp), the tool we use to publish S3, will refuse to overwrite binaries if they exist. In other words, builds are idempotent and safe to restart.

5\. Publish to NPM
------------------

Publishing to NPM changed as of v0.4.0. Refer to the appropriate section depending on which version you intend to release.

### Post-v0.4.0

Just run the following:

```
./scripts/publish-to-npm.js
```

### Pre-v0.4.0

Once the binaries are published, you can publish to NPM. Be careful if you do this on your own machine (you may have sensitive files that aren't excluded by `.npmignore`). I recommend doing this from a clean checkout in a new directory.

```sh
git clone https://github.com/js-platform/node-webrtc.git
cd node-webrtc
git checkout $VERSION
npm publish
```

### Paranoid?

Want to check that things work (e.g., the binaries) before burning an NPM version?

```sh
mkdir -p /tmp/foo
cd /tmp/foo
npm install wrtc@js-platform/node-webrtc#develop
node -e "new (require('wrtc').RTCPeerConnection)().close()"
```

6\. Publish a GitHub Release
----------------------------

Refer to [existing GitHub releases](https://github.com/js-platform/node-webrtc/releases). Basically,

1. Create a GitHub release titled "v$VERSION".
2. Copy the CHANGELOG.md entry for your release into the release notes.
3. Remove the H1 that includes the version number, since it will be duplicated in the GitHub release title.
4. Create or set a tag named "v$VERSION" on the commit you published in Step 5.
5. Click "Publish release".

7\. Bump to the Next Development Version
----------------------------------------

Update package.json's version again by incrementing the patch-level version and suffixing "-dev". "-dev" stands for "development".

That's it! 🎉