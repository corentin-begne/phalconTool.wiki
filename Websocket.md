A server and user class are provided and include in the cli application.<br>  
[Phalcon\Websocket\Server](http://corentin-begne.github.io/phalconTool/docs/Phalcon/Websocket/Server.html)<br> 
[Phalcon\Websocket\Client](http://corentin-begne.github.io/phalconTool/docs/Phalcon/Websocket/User.html)<br>   
To manage the server, a template task and class are include in the default application.
To initialize the communication with the server a library is used client side.

<u><b>Example :</b></u>

**\Websocket\Server [php]**

```php
<?
namespace Websocket;

class Server extends \Phalcon\Websocket\Server{

    protected function process(&$user, &$message) {        
        $msg = json_decode($message, true);
        $fn = $msg['type'].'Event';         
        if(method_exists($this, $fn)){
            $this->$fn($user, $msg['data']);        
        }
    }

    protected function testEvent(&$user, $data) {
        $this->broadcast(json_encode([
            'type'=>'test',
            'data'=>$data
        ]), $user->room);        
    }

    protected function connected(&$user) {
        $this->broadcast(json_encode([
            'type'=>'userConnected',
            'data'=>$user->data
        ]), $user->room, $user->id);        
        $data = json_encode([
            'type'=>'connected',
            'data'=>$this->getUsers($user)
        ]);
        $this->send($user, $data);
    }

    protected function closed(&$user) {
        $this->broadcast(json_encode([
            'type'=>'userDisconnected',
            'data'=>$user->data
        ]), $user->room, $user->id);
    }

    protected function getUsers(&$user){
        $users = [];        
        foreach($this->rooms[$user->room] as $userId => $id){
            if($id === $user->id){
                continue;
            }
            $users[$userId] = $this->users[$id]->data;
        }
        return $users;
    }

}
```