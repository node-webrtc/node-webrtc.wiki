Currently m-c builds a series of standalone programs that are used for testing
of WebRTC. The relevant ones for us live in media/webrtc/signaling/test.

For reference here are what we seem to need in terms of compile flags:

### Include directories
````
	-I.
	-I${MOZDIR}/media/webrtc/trunk/testing/gtest/include
	-I${MOZDIR}/ipc/chromium/src
	-I${MOZDIR}/media/mtransport
	-I${MOZDIR}/media/mtransport/test
	-I${MOZDIR}/media/webrtc/signaling/include
	-I${MOZDIR}/media/webrtc/signaling/src/sipcc/core/sdp
	-I${MOZDIR}/media/webrtc/signaling/src/sipcc/cpr/include
	-I${MOZDIR}/media/webrtc/signaling/src/sipcc/core/includes
	-I${MOZDIR}/media/webrtc/signaling/src/common/browser_logging
	-I${MOZDIR}/media/webrtc/signaling/src/media
	-I${MOZDIR}/media/webrtc/signaling/src/media-conduit
	-I${MOZDIR}/media/webrtc/signaling/src/mediapipeline
	-I${MOZDIR}/media/webrtc/signaling/src/sipcc/include
	-I${MOZDIR}/media/webrtc/signaling/src/peerconnection
	-I${MOZDIR}/media/webrtc/signaling/media-conduit
	-I${MOZDIR}/media/webrtc/trunk/third_party/libjingle/source/
	-I${MOZDIR}/xpcom/base/
	-I${MOZDIR}/media/webrtc/trunk/webrtc
	-I${MOZDIR}/ipc/chromium/src
	-I${MOZDIR}/ipc/glue
	-I../../../../ipc/ipdl/_ipdlheaders
	-I${MOZDIR}/media/webrtc/signaling/test
	-I.
	-I../../../../dist/include
	-I${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/include/nspr
	-I${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/include/nss
	-I../../../../dist/include/testing

````