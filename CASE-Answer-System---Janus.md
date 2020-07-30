# CASE ANSWER SYSTEM


## AWS Kinesis - WebRTC Approach

With Amazon Kinesis Video System, we can build WebRtc realtime Video Communication with Peer-to-Peer RTP Streams. CASE Answer System's Approach to use Case Call Box Perr-to-Peer WebRtc was wrong. Since AWS Kinesis only offer Singlling and TURN Service, which has limitation on Call Box's Business Logic and Use Case.

Peer-to-peer communication for WebRTC assumes a direct exchange of media content between two browsers. Unfortunately, the purely direct exchange may not always be possible, as a browser may be located behind a symmetric Network Address Translator (NAT). NATs force WebRTC applications to use TURN servers located in the public Internet for forwarding of media data between browsers.

![AWS Kinesis](https://github.com/feelpatel/document/blob/master/Snip20200730_5.png)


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


## Case Answer System : System Architecture 


## RPI : Broadcaster Software

### Language: Golang
### Libraries: Pion WebRTC, GStreamer, GPIO (for GPIO Operations on PI)
### Secruity: SSL/TLS, DTLS
### Protocol: Https, MQTT, WebSocket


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

