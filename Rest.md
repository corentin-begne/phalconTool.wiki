To use the Rest functionality you need to include the class in the loader or active the [API Library](../API).
```
$loader->registerClasses([
    ...
    'Rest' => $config->application->rootDir.'vendor/v-cult/phalcon/src/Tools/Rest.php',
    ...
], true);
```

Example :  
**TestSampleManager[js]**
```
TestSampleManager.prototype.send = function(){
   
}
```
**SampleController [php]** 
```
testAction(){
    Rest::init(); // check request validity
    Rest::checkParams(['id']); // check if required params are in the $_POST data
    try{
      ...
      Rest::renderSuccess();
    } catch(Exception){
      Rest::renderError($e->getMessage()); 
    } 
}
```