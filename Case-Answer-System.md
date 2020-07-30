# **Case Answer System**
- Live Streaming System 
- Admin, Region Admin, Viewer

Application Structure 

![cas](https://i.ibb.co/8sz4Vxv/CAS.png)

# What we are using
- Janus
- MQTT
- WebSocket

1) RESTful, WebSockets, RabbitMQ, MQTT, Nanomsg and UnixSockets API
   
WebSockets Interface
   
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


# Pion Golang Webrtc Library - RPI 
- The Modern Stack for Web Real-Time Communication.
- Pion is fast! With quick build times and Pion works almost everywhere to Mobile, Desktop, Servers, and WASM all with one codebase.

![RPI](https://webrtc.ventures/wp-content/uploads/2019/08/Screen-Shot-2019-08-12-at-9.35.50-AM-600x231.png)

#Kinesis Video Streams WebRTC

![kvs Diagram](https://media-exp1.licdn.com/dms/image/C5612AQHNxVTqZe1PzA/article-cover_image-shrink_600_2000/0?e=1601510400&v=beta&t=_BBwrG6kJy5FbuZ071wqnl3AIdpNo4MHvcb101m8xOI)

- publisher live streaming from the browser and viewer View live video off that publisher. 
- browser-based streaming, RPI based streaming
