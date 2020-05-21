When to Update WebRTC
=====================

It's probably a good idea to update WebRTC whenever a new Chrome stable release is made. We follow the Chrome "milestones" (e.g., M79, M80, etc.). Previously, WebRTC had branch names exactly matching these milestones. These days, you need to look up the particular WebRTC branch used in a given milestone. The exact process is described in this [webrtc-discuss PSA](https://groups.google.com/forum/#!msg/discuss-webrtc/JR7fsoEuqw0/egT626FSAgAJ).

How to Update WebRTC
====================

1\. Update `WEBRTC_REVISION`
----------------------------

In [CMakeLists.txt](https://github.com/js-platform/node-webrtc/blob/develop/CMakeLists.txt), update `WEBRTC_REVISION` to the WebRTC release you'd like to update to. For example, to update to [WebRTC M80](https://chromium.googlesource.com/external/webrtc/+/branch-heads/4044), set `WEBRTC_REVISION` as follows:

```cmake
set(WEBRTC_REVISION branch-heads/4044)
```

Again, you'll need to use the instructions in the webrtc-discuss PSA linked above to go from milestone to branch name.

2\. Rebuild node-webrtc
-----------------------

Rebuild node-webrtc, and see what breaks. This can be done with

```
./node_modules/.bin/ncmake rebuild --debug
```

You may get compiler warnings or errors that need to be addressed. You may also get runtime errors that need to be addressed.

3\. Update THIRD_PARTY_LICENSES.md
----------------------------------

Since we ship precompiled binaries, we need to include licenses for the code we ship. Licenses are included THIRD_PARTY_LICENSES.md, which is generated (manually) from the WebRTC project. It would be great if this were part of the node-webrtc build process, but it's not.

To generate THIRD_PARTY_LICENSES.md, use something like the following command *

```
build/external/libwebrtc/download/src/tools_webrtc/libs/generate_licenses.py \
  --target //:default \
  $OUT_DIR \
  build/external/libwebrtc/build/Debug
```

Then, copy the relevant sections from `$OUT/LICENSE.md` into THIRD_PARTY_LICENSES.md. Keep in mind, `$OUT/LICENSE.md` will change per-platform, so you need to run this command on each platform, and take the union of all the licenses.

\* Todo: Check the actual command for Linux/macOS, and include the command for Windows.

4\. Open a PR
-------------

Open a PR with your changes. If the new version of WebRTC requires, for example, a new version of Microsoft Visual Studio or other build tools, keep in mind that it may require a major version bump for node-webrtc.