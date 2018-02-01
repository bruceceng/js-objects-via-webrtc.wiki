Welcome to the js-objects-via-webrtc wiki!

# Description
Quickly transmit a javascript object from one peer to another. Optimized for repeated transmission of the same object structure with data changing in (or near) real time.

# Purpose
Javascript objects are a good way to represent the state of a system, whether that system be a game, a chemical plant, a chatroom, etc. In some cases this state may change in real time and need to be transmitted to a remote client for display or further processing. The traditional method of transmission is to send only parts of the state or to serialize the entire state as JSON, transmit it via webRTC or another communication channel and then deserialize it on the other side. Unfortunately JSON stringifying and parsing is slow and bandwidth hungry. 

It is possible to over come these limitations by doing some initial processing to determine the data structure. This structure is transmitted to a peer in the traditional manner, but assuming this structure remains constant, for subsequent updates the volatile data can transferred much more efficiently.

The initial developer intends to use this as part of a web based HMI (Human Machine Interface). There are obviously many other use cases.

# Project Goals
The initial project is meant to be a proof of concept. The goal is to build the infrastructure for:
1. Web page based peers that can connect with each other (n-to-n) over webRTC
2. Node.js based webserver for facilitating the initial webRTC handshaking
3. Factory which consumes a javascript object and returns functions for serializing and deserializing that object assuming the structure remains constant.
4. Functions for partitioning, transmitting, and reassembling the javascript object in a non-blocking manner.
5. Achieve 70% speedup on updates of javascript large (~1 MB as JSON) objects. (Clearly depends on many factors) 


