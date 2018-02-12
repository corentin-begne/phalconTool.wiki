A server and user class are provided and include in the cli application.  
<u><b>See :</b></u>  
[Phalcon\Websocket\Server](https://corentin-begne.github.io/phalconTool/docs/Phalcon/Websocket/Server.html)  
[Phalcon\Websocket\Client](https://corentin-begne.github.io/phalconTool/docs/Phalcon/Websocket/User.html)  

To manage the server, a template task and class are include in the default application.  
<u><b>See :</b></u>  
[ServerTask](https://corentin-begne.github.io/phalconTool/docs/ServerTask.html)  
[Websocket\Server](https://corentin-begne.github.io/phalconTool/docs/Websocket/Server.html)  

To initialize the communication with the server a library is used client side.  
[Websocket client](https://corentin-begne.github.io/jsHelpers/docs/WebsocketHelper.html)

<u><b>Example :</b></u>

**TestSampleManager [js]**

```javascript
var TestSampleManager;
(function(){
    "use strict";
    TestSampleManager = function(cb){
        var that = this;
        extendSingleton(TestSampleManager);

        require([
            "bower_components/cb-helpers/websocket",
        ], loaded);

        function loaded(){
            that.socket = WebsocketHelper.getInstance();
            that.init();            
        }
    };

    TestSampleManager.getInstance = function(cb){
        if(isDefined(cb)){
            getSingleton(TestSampleManager, cb);
        } else {
            return getSingleton(TestSampleManager);
        }
    };

    TestSampleManager.prototype.init = function() {
        var that = this;
        var data = {
            id:(new Date()).getTime()
        };
        var roomName = "example";
        this.socket.connect("ws://"+document.domain+":9000/"+roomName, data, connected);

        function connected(){
            that.socket.addEvents({
                "test": test, 
                "userConnected": userConnected, 
                "userDisconnected": userDisconnected, 
                "connected": ready 
            });                        

            // trigger on test event receive
            function test(data){
                console.log("receive test event", data);
            }

            // trigger on user connect to the room
            function userConnected(data){
                console.log("new user connected", data);
            }

            // trigger on user disconnect from room
            function userDisconnected(data){
                console.log("user leave room", data);
            }

            // trigger on connect success in the room
            function ready(data){
                console.log("connected to room", data);
                if(count(data) > 0){ // some users in room send test event
                    that.socket.send("test", {
                        msg:"yo"
                    });
                }
            }
        }
    };        
})();
```

The Websocket server support https, just pass in the constructor the certificat in PEM format :  
**ServerTask.php**

```php
$server = new Server('0.0.0.0','9000', [
    'pem'=>$this->config->application->rootDir.'ssl/server.pem',
    'crt'=>$this->config->application->rootDir.'ssl/server.cer',
]);
```

Then change in socket connection client side :

```javascript
this.socket.connect("wss://"+document.domain+":9000/"+roomName, data, connected);
```