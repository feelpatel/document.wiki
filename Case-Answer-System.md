# **Case Answer System**
- Live Streaming System 
- Admin, Region Admin, Viewer

Application Structure 

![cas](https://i.ibb.co/0CMgFgV/CAS-1.png)

# What we are using
- Janus
- MQTT
- WebSocket

1) RESTful, WebSockets, RabbitMQ, MQTT, Nanomsg and UnixSockets API
   
WebSockets Interface
   ![ev](https://i.ibb.co/C1wm5WD/scaling-webrtc.jpg)
WebSockets provide a more efficient means for implementing bidirectional communication. This is especially useful if you're wrapping the Janus API on your servers, as it allows you to avoid all the noise and overhead introduced by several concurrent HTTP transactions and long polls by relying on what may be seen as a single "control channel".

[More Detail Click Here](https://janus.conf.meetecho.com/docs/rest.html#WS)

2) Authenticating the Janus API

By default no authentication is involved when using the Janus API. This means that the API is completely open, and that everybody can talk to Janus and its plugins and set up media connections. There are times, though, where limiting access to Janus may be desirable, e.g., when you want to prevent unauthorized users to join a service you created, or when you wrap the Janus API in your server and you want your application to be the only one to be able to interact with Janus from a messaging perspective.
we are use Stored token based authentication mechanism

[More Detail Click Here](https://janus.conf.meetecho.com/docs/auth.html)

3) Admin/Monitor API 

Admin/Monitor API that can be used to ask Janus for more specific information related to sessions and handles. This is especially useful when you want to debug issues at the media level.

[More Detail Click Here](https://janus.conf.meetecho.com/docs/admin.html)

4) Event Handlers

session related events (e.g., session created/destroyed, etc.);
handle related events (e.g., handle attached/detached, etc.);
WebRTC related events (e.g., PeerConnection up/down, ICE updates, DTLS updates, etc.);
media related events (e.g., media started/stopped flowing, stats on packets/bytes, etc.);

[More Detail Click Here](https://janus.conf.meetecho.com/docs/eventhandlers.html)


5) Videroom Plugin 

![video room](https://image.slidesharecdn.com/rtc2019-janus-workshop-191028095144/95/janus-workshop-rtc2019-beijing-74-638.jpg?cb=1572256479)

This is a plugin implementing a videoconferencing SFU (Selective Forwarding Unit) for Janus, that is an audio/video router. This means that the plugin implements a virtual conferencing room peers can join and leave at any time. This room is based on a Publish/Subscribe pattern. Each peer can publish his/her own live audio/video feeds: this feed becomes an available stream in the room the other participants can attach to. This means that this plugin allows the realization of several different scenarios, ranging from a simple webinar (one speaker, several watchers) to a fully meshed video conference (each peer sending and receiving to and from all the others).

[More Detail Click Here](https://janus.conf.meetecho.com/docs/videoroom.html)

Janus
- the core implements the webrtc stack - ICE,
- plugins expose over the different transports - WebSockets, RabbitMQ, MQTT,

TURN
RTCPeerConnection tries to set up direct communication between peers over UDP. If that fails, RTCPeerConnection resorts to TCP. If that fails, TURN servers can be used as a fallback, relaying data between endpoints.
TURN is used to relay audio/video/data streaming between peers, not signaling data!
TURN servers have public addresses, so they can be contacted by peers even if the peers are behind firewalls or proxies. TURN servers have a conceptually simple task — to relay a stream — but, unlike STUN servers, they inherently consume a lot of bandwidth. In other words, TURN servers need to be beefier.
![turn](https://i.ibb.co/2ZjvSc2/turn.png)

***

# Pion Golang Webrtc Library - RPI 
- The Modern Stack for Web Real-Time Communication.
- Pion is fast! With quick build times and Pion works almost everywhere to Mobile, Desktop, Servers, and WASM all with one codebase.

![RPI](https://webrtc.ventures/wp-content/uploads/2019/08/Screen-Shot-2019-08-12-at-9.35.50-AM-600x231.png)

***

#Kinesis Video Streams WebRTC

![kvs Diagram](https://media-exp1.licdn.com/dms/image/C5612AQHNxVTqZe1PzA/article-cover_image-shrink_600_2000/0?e=1601510400&v=beta&t=_BBwrG6kJy5FbuZ071wqnl3AIdpNo4MHvcb101m8xOI)

- publisher live streaming from the browser and viewer View live video off that publisher. 
- browser-based streaming, RPI based streaming
