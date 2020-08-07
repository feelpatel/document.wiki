# CASE ANSWER SYSTEM


## Janus WebRTC Media Server - Mesh Network of WebRTC Media Server Approach

Janus is a WebRTC Server developed by Meetecho conceived to be a general purpose one. Any specific feature/application is provided by server side plugins, that browsers can then contact via Janus to take advantage of the functionality they provide. 

For CASE Answer System - Proposed Architecture based on Janus WebRTC Medica Server


- Janus Media Server is Open Source Software, which can be use GNU General Public License Version 3.
- Janus act as central Media Server for All WebRTC Connection, it will create Peer to Peer Connection between Janus Media Server and CallBox as **Publisher** which then relay to N Number of Peers as **Subscribers**.
- Janus Media Server - will Record onlgoin Live stream and store it on S3 or Media Storage Servers for Later Playback as VOD.
- Janus Media Server - can be deployed as Mesh Network, based on network load to achieve Unlimited number of Pub/Sub Channels.
- There are more benefits which can be seen on Janus's Web for Different Usecases. `https://janus.conf.meetecho.com/`

### Examples and Cases of WebRTC Network

![Janus Geo Distributed Network](https://image.slidesharecdn.com/rtc2019-janus-workshop-191028095144/95/janus-workshop-rtc2019-beijing-80-638.jpg?cb=1572256479)

![Multi Node, Multi Location](https://ltwus2ix28x10gixx34jeigv-wpengine.netdna-ssl.com/wp-content/uploads/2018/11/jitsi-meet-architecture.png)


### Benchmark

![Benchmark - SFU Load Test](https://www.programmersought.com/images/196/18a0af69e54816c7b46f9a1e4dd7c72c.JPEG)





## Implementation in CASE Answer System.

### Selective Forwarding Unit

Selective Forwarding Units (SFUs) are the most popular modern approach. In the SFU architecture, every participant sends his or her media stream to a centralized server (SFU) and receives streams from all other participants via the same central server. The architecture allows the call participant to send multiple media streams to the SFU, where the SFU may decide which of the media streams should be forwarded to the other call participants.


![SFU](https://github.com/feelpatel/document/blob/master/pyexv98ybh921.png)

### Janus VideoRoom Plugin

This is a plugin implementing a videoconferencing SFU (Selective Forwarding Unit) for Janus, that is an audio/video router. This means that the plugin implements a virtual conferencing room peers can join and leave at any time. This room is based on a Publish/Subscribe pattern. Each peer can publish his/her own live audio/video feeds: this feed becomes an available stream in the room the other participants can attach to. This means that this plugin allows the realization of several different scenarios, ranging from a simple webinar (one speaker, several watchers) to a fully meshed video conference (each peer sending and receiving to and from all the others).

Considering that this plugin allows for several different WebRTC PeerConnections to be on at the same time for the same peer (specifically, each peer potentially has 1 PeerConnection on for publishing and N on for subscriptions from other peers), each peer may need to attach several times to the same plugin for every stream: this means that each peer needs to have at least one handle active for managing its relation with the plugin (joining a room, leaving a room, muting/unmuting, publishing, receiving events), and needs to open a new one each time he/she wants to subscribe to a feed from another publisher participant. The handle used for a subscription, however, would be logically a "slave" to the master one used for managing the room: this means that it cannot be used, for instance, to unmute in the room, as its only purpose would be to provide a context in which creating the recvonly PeerConnection for the subscription to an active publisher participant.


### Janus Admin/Monitor API

Admin/Monitor API that can be used to ask Janus for more specific information related to sessions and handles. This is especially useful when you want to debug issues at the media level.

#### CASE Answer System Usage

Janus Admin/Monitor API used in BackOffice / Backend Services to Maintain Janus Media Server's Networks and Services - Centrally. 

Interface used to control Janus Admin/Monitor API using RESTFul API or MQTT whichever suits in Business Logic.

- Generic Request: get info annd ping on Janus Instances
- Configure Related Requests
- Token-related requests
- Session-related requests
- Handle- and WebRTC-related requests
- Event handlers-related requests
- Custom logging-related requests
- Helper requests

### VideoRoom plugin

VideoRoom Plugin used to create Rooms for Each CallBox.

- VideoRoom Publishers: CallBox (RPI)
In a VideoRoom, publishers are those participant handles that are able (although may choose not to, more on this later) publish media in the room, and as such become feeds that you can subscribe to.

- VideoRoom Publishers/Subscriber: Web Client (Browser)

In a VideoRoom, subscribers are NOT participants, but simply handles that will be used exclusively to receive media from a specific publisher in the room. Since they're not participants per se, they're basically streams that can be (and typically are) associated to publisher handles as the ones we introduced in the previous section, whether active or not.


### Recordings

Janus supports recordings of WebRTC sessions out of the box, assuming plugins take advantage of the feature. Specifically, recording as a functionality is implemented in the Janus core, specifically using the janus_recorder structure and the related methods. When enabled, media streams are recorded to a custom format (that we introduce below): as such, it's then up to individual plugins to expose ways for users to configure/start/stop recordings, and using the core functionality to actually implementing the recording part. At the time of writing, most plugins do implement it.

### Reference Link
- WebSockets Interface (https://janus.conf.meetecho.com/docs/rest.html#WS)
- Authenticating the Janus API (https://janus.conf.meetecho.com/docs/auth.html)
- Admin/Monitor API (https://janus.conf.meetecho.com/docs/admin.html)
- Event Handlers Documentation (https://janus.conf.meetecho.com/docs/eventhandlers.html)
- VideoRoom Plugin Documentation (https://janus.conf.meetecho.com/docs/videoroom.html)

## Case Answer System : System Architecture 


## RPI : Broadcaster Software

- Language: `Golang`
- Libraries: `Pion WebRTC, GStreamer, GPIO (for GPIO Operations on PI)`
- Secruity: `SSL/TLS, DTLS`
- Protocol: `Https, MQTT, WebSocket`


![System Architecture](https://github.com/feelpatel/document/blob/master/CAS.jpg)

- RED Arrow -> WebRTC Connection over Websocket, DTLS Security for RTC Channel
- Blue Arrow -> Https Connections over SSL/TLS
- Purpler Arrow -> MQTT Connection over Https/TLS


### Task Implementation on CASE - P2

1. Back Office/Admin : Backend to Implement Functionalities

- Implement MQTT Service with AWS for Callbox Monitoring and Provisioning, Pub/Sub Channels.
- Implement Janus's API for Admin,Monitoring, Event Handling

2. Raspberry PI: CallBox

- Implement MQTT Service to Connect/Discover CASE System and Attach to it.
- Implement Business Logic based on CallBox Features for P2 (To be Discussed).
- Get Provisioning Profiles, Certificates, Credentials and Service Endpoints from Back-end.
- Create ISO file for ArchLinux-ARM64 OS.
- Benchmark Performance for CPU, GPU, Power Consumption and Optimize Service Software.

3. Browser Client: JavaScript FrontEnd
- Implement Publish/Subscribe - Janus Video Room Plugin

4. Janus Media Server
- Implement and Configure Janus for CASE Answer System Business Logic.
- Recording for Live Rooms, Storage to AWS S3 Bucket.
- Create Multi Node, Multi Region Network
- Program AWS Based Auto Deploy/Destroy Script for Backoffice Operation or Automated Operation.


***
# Janus JavaScript API


1. Add Janus Library
 
	Using janus.js
	As a first step, you should include the Janus library in your project. Depending on your needs you can either use janus.js or one of the generated JavaScript module variants of it.

	`<script type="text/javascript" src="janus.js" ></script>`

2. Init Janus object

	The core of the JavaScript API is the Janus object. This object needs to be initialized the first time it is used in a page. This can be done using the static init method of the object, which accepts the following options:

	debug: whether debug should be enabled on the JavaScript console, and what levels
	true or "all": all debuggers enabled (Janus.trace, Janus.debug, Janus.log, Janus.warn, Janus.error)
	array (e.g., ["trace", "warn"]): only enable selected debuggers (allowed tokens: trace, debug, log, warn, error)
	false: disable all debuggers
	callback: a user provided function that is invoked when the initialization is complete
	dependencies: a user provided implementation of Janus library dependencies

   `Janus.init({ 
   debug: true, 
   callback: function() {
   // Done!
   });`

3. create Session
 
	Once the library has been initialized, you can start creating sessions.
	Creating a session is quite easy. You just need to use the new constructor to create a new Janus object that will handle your interaction with the server. Considering the dynamic and asynchronous nature of Janus sessions (events may occur at any time), there are several properties and callbacks you can configure when creating a session:

	server: the address of the server as a specific address (e.g., http://yourserver:8088/janus to use the plain HTTP API or ws://yourserver:8188/ for WebSockets) or as an array of addresses to try sequentially to allow automatic for fallback/failover during setup;
	iceServers: a list of STUN/TURN servers to use (a default STUN server will be used if you skip this property);
	ipv6: whether IPv6 candidates should be gathered or not;
	withCredentials: whether the withCredentials property of XHR requests should be enabled or not (false by default, and only valid when using HTTP as a transport, ignored for WebSockets);
	max_poll_events: the number of events that should be returned when polling; the default is 1 (polling returns an object), passing a higher number will have the backend return an array of objects instead (again, only valid for HTTP usage as this is strictly related to long polling, ignored for WebSockets);
	destroyOnUnload: whether we should destroy automatically try and destroy this session via Janus API when onbeforeunload is called (true by default);
	token , apisecret: optional parameters only needed in case you're Authenticating the Janus API ;
	a set of callbacks to be notified about events, namely:
	success: the session was successfully created and is ready to be used;
	error: the session was NOT successfully created;
	destroyed: the session was destroyed and can't be used any more.

	`janus = new Janus({
			server: 'wss://yourserver:8088/janus',
			iceServers: [
				{
					url: your_trun_stun,
					username: "username",
					credential: "password"
				}
			],
	                success: function() {
	                        // Done! attach to plugin XYZ
	                },
	                error: function(cause) {
	                        // Error, can't go on...
	                },
		});`


4. Attach 

	Once created, this object represents your session with the server. you can interact with a Janus object in several different ways.
	The most important property is obviously the attach() method, as it's what will allow you to exploit the features of a plugin to manipulate the media sent and/or received by a PeerConnection in your web page.

	plugin: the unique package name of the plugin (e.g., janus.plugin.echotest ) we are use janus.plugin.videoroom
	opaqueId: an optional opaque string meaningful to your application
	success: the handle was successfully created and is ready to be used;
	error: the handle was NOT successfully created;
	webrtcState: this callback is triggered with a true value when the PeerConnection associated to a handle becomes active (so ICE, DTLS and everything else succeeded) from the Janus perspective, while false is triggered when the PeerConnection goes down instead; useful to figure out when WebRTC is actually up and running between you and Janus (e.g., to notify a user they're actually now active in a conference); notice that in case of false a reason string may be present as an optional parameter;
	iceState: this callback is triggered when the ICE state for the PeerConnection associated to the handle changes: the argument of the callback is the new state as a string (e.g., "connected" or "failed");
	mediaState: this callback is triggered when Janus starts or stops receiving your media: for instance, a mediaState with type=audio and on=true means Janus started receiving your audio stream (or started getting them again after a pause of more than a second); a mediaState with type=video and on=false means Janus hasn't received any video from you in the last second, after a start was detected before; useful to figure out when Janus actually started handling your media, or to detect problems on the media path (e.g., media never started, or stopped at some time);
	onmessage: a message/event has been received from the plugin;
	onlocalstream: a local MediaStream is available and ready to be displayed;
	onremotestream: a remote MediaStream is available and ready to be displayed;

	`             janus.attach({
			plugin: "janus.plugin.videoroom",
			opaqueId: "callbox-" + Janus.randomString(12),
			success: function(handle) {
				 // Plugin attached! 'pluginHandle' is our handle
	    	        },
			error: function(cause) {
	                        // Couldn't attach to the plugin
	                },		
			webrtcState: function(state) {
			   //notify true when user activate other wise false
			},
			iceState: function(state) {
			    //ICE state for the PeerConnection associated to the handle changes
			},
			mediaState: function(medium, on) {
			    // media change event
			},		
			onmessage: function(msg, jsep) {
			    // We got a message/event (msg) from the plugin                    
			},
			onlocalstream: function(stream) {
			    // We have a local stream (getUserMedia worked!) to display						
			},
			onremotestream: function(stream) {
			    // We have a remote stream (working PeerConnection!) to display
			}
		});`

5.  create Room 

	when publisher create call box  we are send request to janus create room for that call box .
	create can be used to create a new video room, and has to be formatted as follows:

	`{
	        "request" : "create",
	        "room" : <unique numeric ID, optional, chosen by plugin if missing>,
	        "permanent" : <true|false, whether the room should be saved in the config file, default=false>,
	        "description" : "<pretty name of the room, optional>",
	        "secret" : "<password required to edit/destroy the room, optional>",
	        "pin" : "<password required to join the room, optional>",
	        "is_private" : <true|false, whether the room should appear in a list request>,
	        "allowed" : [ array of string tokens users can use to join this room, optional],
	}`

6. create Publisher

	once, plugin attach success then publishers are those participant handles that are able to publish media in the room, and as such become feeds that you can subscribe to.

	`success: function(handle) {
	 sfu = handle
	  sfu.send({
	   message: {
	    "request": "join",
	    "room": room,
	    "ptype": "publisher",
	    "id" : publisherId,
	    "display":"newRoom"
	   }
	  });
	}`

7. Create Offer 
	The createOffer() method of the PeerConnection interface initiates the creation of an SDP offer for the purpose of starting a new WebRTC connection to a remote peer. The SDP offer includes information about any MediaStreamTracks already attached to the WebRTC session, codec, and options supported by the browser, for the purpose of being sent over the signaling channel to a potential peer to request a connection or to update the configuration of an existing connection.

	`                                       sfu.createOffer(	
						{
							iceRestart: true,
							media: { audioRecv: false, videoRecv: false, audioSend: true, videoSend: true },
							success: function(jsep) {
								var publish = { "request": "configure", "audio": true, "video": true};			
								sfu.send({"message": publish, "jsep":jsep});
							},
							error: janusError
						});	`  

8. Configure publisher 

	configure can be used to modify some of the participation settings 
	audiocodec = default=opus 
	videocodec = default=vp8

	`var publish = { "request": "configure", "audio": true, "video": true};
	 sfu.send({"message": publish, "jsep":jsep});`

9.  join subscriber
 
	in a VideoRoom, subscribers are NOT participants, but simply handles that will be used exclusively to receive media from a specific publisher in the room.

	 `var  listen = { "request":  "join", "room":  room, "ptype":  "subscriber", "feed":  publisherId };
	remoteFeed.send({"message":  listen});`

10. create Answer 

	The createAnswer() method on the PeerConnection interface creates an SDP answer to an offer received from a remote peer during the offer/answer negotiation of a WebRTC connection.
	
     `remoteFeed.createAnswer( {
    	    jsep:  jsep,
    	    media: { audioSend:  false, videoSend:  false },
    	    success:  function(jsep) {
    		    var  body = { "request":  "start", "room":  room };
    		    remoteFeed.send({"message":  body, "jsep":  jsep});
    	    },
        error:  janusError
        });`

11. start 

      start allows you to start receiving media from a publisher.

      ` var  body = { "request":  "start", "room":  room };
      remoteFeed.send({"message":  body, "jsep":  jsep});`
      
12. unpublish and leave

	unpublish can be used to stop sending media to broadcast to the other participants and leave allows you to leave a video room.
			
	`var unPublish = { "request": "unpublish"};
	var leave = { "request": "leave"};
	sfu.send({"message": unPublish});
	sfu.send({"message": leave});`
