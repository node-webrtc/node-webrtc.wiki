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


### Defines
````
	-DUSE_FAKE_MEDIA_STREAMS
	-DGTEST_USE_OWN_TR1_TUPLE=1
	-DNO_NSPR_10_SUPPORT
	-DOS_POSIX=1
	-DOS_MACOSX=1
	-DNO_X11
	-DDEBUG
	-D_DEBUG
	-DTRACING
	-DMOZILLA_CLIENT
````

The GTEST probably isn't needed b/c we will not be using GTEST And some of the other stuff is obviously platform-specific.


### Link libraries (Mac)
````
	-Wl,-executable_path,${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/bin
	-L../../../../dist/bin
	-L../../../../dist/lib
	${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/bin/XUL
	-lmozalloc
	-L${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/lib
	-lnspr4
	-lplc4
	-lplds4
	-lcrmf
	-lsmime3
	-lssl3
	-lnss3
	-lnssutil3
	../../../../xpcom/glue/libxpcomglue_s.a
	../../../../media/mtransport/standalone/libmtransport_s.a
	../../../../media/webrtc/signalingtest/signaling_ecc/libecc.a
	../../../../media/webrtc/signalingtest/signaling_sipcc/libsipcc.a
	../../../../layout/media/libgkmedias.a
	../../../../media/webrtc/trunk/testing/gtest_gtest/libgtest.a
	../../../../netwerk/srtp/src/libnksrtp_s.a

        [ Apple Frameworks]

	${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/lib/libxpcomglue_s.a
	${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/bin/XUL
        -lmozalloc	
        -L${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/lib	-lnspr4
	-lplc4
	-lplds4
	${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/lib/libjs_static.a
	${MOZDIR}/obj-x86_64-apple-darwin10.8.0/modules/zlib/src/libmozz.a
	-L${MOZDIR}/obj-x86_64-apple-darwin10.8.0/dist/lib
	-lmozglue
````