Voting
========

The voting protocol is implemented over a vanilla websocket, and is identified on the wire as `hybi-13`. All messages are valid `json`, and are wrapped in objects. This protocol is considered `unsecured` and `basic`. The general process is as follows:

+ user(s) connect(s)
+ user(s) vote
+ vote(s) are broadcast to all other users
+ backend determines when a vote affects the [tracklist](https://docs.mopidy.com/en/latest/api/core/#mopidy.core.TracklistController), and modifies it

## Initial Message

__Description:__ The first message that is received by a client. Identifies the client, with a given id and generated username.  
__Request:__ _Not applicable_  
__Response:__ `{id:"<some uuid v4>", username: "<some string>"}`

## Online Message

__Description:__ The message that is broadcast when another client connects. _note: clients won't recieve their own online message._  
__Request:__ _Not applicable_  
__Response:__ `{status: "ONLINE", username: "<some string>"}`

## Vote Message

__Description:__ The message that a client sends when they wish to vote on a song. This will trigger a [Vote Notification Message](#vote-notification-message) on all other clients.  
__Request:__ `{vtype:("upvote"||"downvote"), uri:"<track uri>"}`  
__Response:__ `{status: "OK"}`

## Vote Notification Message

__Description:__ The message that a client receives when another client issues a vote. This _may or may not_ indicate a song or tracklist change.  
__Request:__ _Not applicable_  
__Response:__ `{vtype:("upvote"||"downvote"), uri:"<track uri>", username: "<some string>"}`

## Offline Message

__Description:__ The message that is broadcast when a client disconnects.  
__Request:__ _Not applicable_  
__Response:__ `{status: "OFFLINE", username: "<some string>"}`