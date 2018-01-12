To use the Rest functionality you need to include the class in the loader or active the [API Library](../API).
```php
<?
$loader->registerClasses([
    //...
    'Rest' => $config->application->rootDir.'vendor/v-cult/phalcon/src/Tools/Rest.php',
    //...
], true);
```

Example :  

**View [sample/test.phtml]**
```html
<<<form class='action' preventDefault stopPropagation action-data='<&#63;=json_encode([     
        'type' => 'submit',
        'fn' => 'action',
        'class' => 'TestSampleManager',
        'name' => 'save'
    ])&#63;>'>
    <<&#63;=\Phalcon\Tag::hiddenField([
        'id'
    ])>
    <<&#63;=\Phalcon\Tag::textField('username'))>
    <<&#63;=Phalcon\Tag::submitButton([
        'Send'
    ])?>
<</<form<>
```
**TestSampleManager [js]**
```javascript
TestSampleManager.prototype.save = function(element){
    var that = this;
    this.action.sendForm(this.basePath+"save", new FormData($(element)[0]), complete);

    function complete(result){
        if(!result.success){
            console.error(result.error);
            return false;
        }
        console.log(result.data);
    }
}
```
**SampleController [php]** 
```php
<?
testAction(){
    Phalcon\Tag::setDefault('id', time());
}

saveAction(){
    Rest::init(); // check request validity
    Rest::checkParams(['id', 'username']); // check if required params
    try{
      //...
      Rest::renderSuccess();
    } catch(Exception){
      Rest::renderError($e->getMessage()); 
    } 
}
```