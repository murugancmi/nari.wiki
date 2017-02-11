# NARI Brower API #

NARI provides a complete, configurable, and easy-to-use Browser API which built on top of WebRTC.

### [NARI](http://telecmi.com)

## Setup


**Include the SDK**

```html
<script src="lib/nari.min.js"></script>
```

**Create Telecmi Object**  
Following syntax used to initialize telecmi object
```javascript
var telecmi = new nari();
```

## Create Socket Connection
**Register**

Using this syntax you can register with server
```javascript
telecmi.register(userid)
//It will create websocket connection with server
```

Note: userid should be unique for each user.


## calls
**Audio Call**

Using this syntax you can make Audio call
```javascript
  telecmi.audioCall('remoteuser');
  //using this syntax you can make audio call
```
**Video Call**

Using this syntax you can make Video call
```javascript
  telecmi.videoCall('remoteuser');
  //using this syntax you can make video call
```
**Data Call**

Using this syntax you can make data channel
```javascript
  telecmi.dataCall('remoteuser');
  //using this syntax you can make data cmiChannel
```

## Media Method's
**localstream**

Using this syntax you can get localstream
```javascript
  telecmi.onlocalstream=function(stream){
    //stream object contain localstream
  };
```

**remotestream**

Using this syntax you can get remotestream
```javascript
  telecmi.onremotestream=function(stream){
    //stream.stream object contain remotestream
  };
```

**Answer**

Using this syntax you can accept incomming call
```javascript
  telecmi.accept();
```



**Reject**

Using this syntax you can reject incomming call
```javascript
  telecmi.reject();
```

**Bye**

Using this syntax you can hangup your call
```javascript
  telecmi.bye();
  //Its hangup your call
```
**Mute/Unmute**

Using this syntax you can mute and unmute your mic
```javascript
  telecmi.audiotonggle();
  //When you call this method first time it will mute mic ,if you call second time it will unmute you mic
```

**Pause/Play**

Using this syntax you can Pause and Play your Camera
```javascript
  telecmi.videotonggle();
  //When you call this method first time it will Pause Camera ,if you call second time it will resume you camera.
```
## Data Channel Method's
**onMSG**

Using this syntax you can receive message
```javascript
  telecmi.onMSG=function(data)
  {
  //data message 
  }
```

**sendMSG**

Using this syntax you can send message
```javascript
  telecmi.sendMSG({name:'murugan',age:26})
```

## Event Handler


**onFire**

Using this callback you can get all the event related to Websocket Socket.
```javascript
  telecmi.onFire=function(data){
  //Data is JSON it contain event and status
  };
```

**onRTC**

Using this callback you can get all the event related to RTC connection.
```javascript
  telecmi.onRTC=function(data){
  //Data is JSON it contain event and status
  };
```

**onChannel**

Using this callback you can get all the event related to Datachannel connection.
```javascript
  telecmi.onChannel=function(data){
  //Data is JSON it contain event and status
  };
```
## [List of event and status ](https://github.com/murugancmi/nari/wiki/browserstatus)
