## Introduction
[Node-webrtc](https://github.com/js-platform/node-webrtc) is a NodeJs wrapper module around [WebRTC](https://webrtc.org/)’s compiled binaries. After installing the node-webrtc module by, for example, running the following [npm](https://www.npmjs.com/) command: 
```
npm install wrtc
```
...you should get a copy of the corresponding adapted WebRTC binaries for NodeJs and your Operating System (OS) in the following directory:
> node_modules/wrtc/build/wrtc/v{{your_version_number}}/Release/node-v{{your_version_number}}-{{your_operating_system}}-{{system_architecture}} /wrtc.node

![Node WebRTC Build Dir Structure](https://jlison.github.io/images/shots/2016-09-12/node-webrtc-build-dir-structure-r3k7.png)

The Node-webrtc module will do the rest, by acting as a bridge between your wrtc.node binaries and your javascript code in NodeJs. 

## Building wrtc.node from source
In certain situations, for example, when running into a [symbol XOpenDisplay lookup error](https://github.com/js-platform/node-webrtc/issues/281), it may be necessary to build the binary `wrtc.node` from source. In order to do so, you can clone the [build-webrtc](https://github.com/markandrus/build-webrtc) project (maintained by [markandrus](https://github.com/markandrus)), and build from source a new `wrtc.node` adapted for your OS and your necessities.

1) Start by cloning [build-webrtc](https://github.com/markandrus/build-webrtc) into your machine:
```
cd $HOME
git clone https://github.com/markandrus/build-webrtc.git
cd build-webrtc/
```
2) Edit your environment variables before building:
```
vi jakelib/environment.js
```
For example, if you are trying to solve a [symbol XOpenDisplay lookup error](https://github.com/js-platform/node-webrtc/issues/281) you may want to follow [manuguerra](https://github.com/manuguerra)’s advice and add:

```
'include_pulse_audio=0',
'include_internal_video_render=0'
```
… into your `environment.js` file.

![build-webrtc environment.js file edition](https://jlison.github.io/images/shots/2016-09-12/build-webrtc-edit-jakelib-environment-3e4a.png)

3) Build WebRTC by running:
```
npm install
npm run build-webrtc
```
*Note: this command will probably take a loooong time to finish.*

4) Now you should have a file named `libwebrtc.a` in your:
> build-webrtc/lib

… directory.

5) Copy WebRTC headers from your WebRTC checkout into the include directory by running the command:
```
npm run copy-webrtc-headers
```
6) If you open your `lib` and `include` folders inside `build-webrtc`, you should see something like this:
![build-webrtc lib and include files](https://jlison.github.io/images/shots/2016-09-12/build-webrtc-lib-includes-h9z2.png)

7) Proceed to clone [Node-webrtc](https://github.com/js-platform/node-webrtc) into a different directory:
```
cd $HOME
git clone https://github.com/js-platform/node-webrtc.git
cd node-webrtc/
```

8) Copy the `include` and `lib` folders that you got from `build-webrtc` into the following folder:
> node-webrtc/third_party/webrtc/

… inside `node-webrtc`

![node-webrtc third-party-folder](https://jlison.github.io/images/shots/2016-09-12/node-webrtc-third-party-files-w6c8.png)

9) Run `npm install --build-from-source`. You should see a new wrtc.node binary in:
> node-webrtc/build/Release
![node-webrtc Build Release wrtc.node file](https://jlison.github.io/images/shots/2016-09-12/node-webrtc-build-release-files-j2f5.png)

Now you have a new updated `wrtc.node` binary file, freshly built from source, that is ready to be used in your NodeJs WebRTC related project.




## OSX

## Linux

### defines
* __STRICT_ANSI__