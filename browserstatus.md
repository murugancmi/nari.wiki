# NARI API #

NARI provides a complete, configurable, and easy-to-use Browser API which built on top of WebRTC.
### [Telecmi](http://telecmi.com)
## Status
**onFire**

Using this callback you can get all the event related to  websocket.
```javascript
  telecmi.onFire=function(data){
  //Data is JSON it contain event and status
  };
```
***Example***
```javascript
  telecmi.onFire=function(data){
  if(data.event=='register'&& data.status==true){
   //register successfully do your stuff here
     }
 };
```

## List of event and status

| Event      | Status     | Description
| ------------- |:-------------:|:-------------:|
| connect  | true | This event fired when websocket connection open |
| disconnected  | close | This event fired when websocket connection close |
| register | true | This event fired when you successfully register |
| register | false | This event fired when you fails to register  |


**onRTC**

Using this callback you can get all the event related to  RTC(peer connection).
```javascript
  telecmi.onRTC=function(data){
  //Data is JSON it contain event and status
  };
```
***Example***
```javascript
  telecmi.onRTC=function(data){
  if(data.event=='invite'&& data.status==true){
   //register successfully do your stuff here
     }
 };
```

## List of event and status

| Event      | Status     | Description
| ------------- |:-------------:|:-------------:|
| busy  | busy | This event fired when remote user busy |
| invite | invite | This event fired when you got call from remote user |
| trying | trying | This event fired when call reached remote user |
| ringing | ringing | This event fired when remote user accept you call  |
| media | deny | This event fired when usermedia fails ,Its contain desc fiels in object |
| peer | connecting | This event fired when peer connection try to connecting |
| peer | connected | This event fired when peer connection connected|
| peer | disconnected | This event fired when peer connection disconnected |
| peer | closed | This event fired when peer connection closed |
| peer | failed | This event fired when peer connection failed|
**onChannel**

Using this callback you can get all the event related to  datachannel.
```javascript
  telecmi.onChannel=function(data){
  //Data is JSON it contain event and status
  };
```
***Example***
```javascript
  telecmi.onChannel=function(data){
  if(data.event=='open'&& data.status==true){
   //register successfully do your stuff here
     }
 };
```

## List of event and status

| Event      | Status     | Description
| ------------- |:-------------:|:-------------:|
| open  | true | This event fired when channel open |
| closed | true | This event fired when channel closed|
| error | true | This event fired when channel error |
