To use the Rest functionality you need to include the class in the loader or active the [API Library](API).
<u><b>See :</b></u> [full doc](https://corentin-begne.github.io/phalconTool/docs/Rest.html)

```php
<?
$loader->registerClasses([
    //...
    'Rest' => $config->application->rootDir.'vendor/v-cult/phalcon/src/Tools/Rest.php',
    //...
], true);
```

<b><u>Example :</u></b>  

**View [sample/test.phtml]**

<u><b>See :</b></u>  
[ManagerModel](https://corentin-begne.github.io/jsModels/docs/ManagerModel.html)  

```html
<form class='action' preventDefault stopPropagation action-data='<?=json_encode([     
        'type' => 'submit',
        'fn' => 'action',
        'class' => 'TestSampleManager',
        'name' => 'save'
    ])?>'>
    <?=\Phalcon\Tag::hiddenField([
        'id'
    ])>
    <?=\Phalcon\Tag::textField('username'))>
    <?=Phalcon\Tag::submitButton([
        'Send'
    ])?>
</form>
```
**TestSampleManager [js]**

<u><b>See :</b></u>  
[ActionModel](https://corentin-begne.github.io/jsModels/docs/ActionModel.html)  
[ActionHelper](https://corentin-begne.github.io/jsHelpers/docs/ActionHelper.html)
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
function testAction(){
    Phalcon\Tag::setDefault('id', time());
}

function saveAction(){
    Rest::init(); // check request validity
    Rest::checkParams(['id', 'username']); // check required params
    try{
      //...
      Rest::renderSuccess();
    } catch(Exception){
      Rest::renderError($e->getMessage()); 
    } 
}
```