This library is manager by the [ApiController](https://corentin-begne.github.io/phalconTool/docs/ApiController.html) provide some endpoint access using the [Rest](https://corentin-begne.github.io/phalconTool/docs/Rest.html) class.  
The Api is accessible by [ActionModel](https://corentin-begne.github.io/jsModels/docs/ActionModel.html#api) on client side calling  api function.  

### Enpoints

http://localhost/api/[model]+[modeln]/find/  
[Api#find](https://corentin-begne.github.io/phalconTool/docs/ApiController.html#method_findAction)  
All parameters are optionals  

```javascript
{
    conditions:[{ // array of all conditions to check
        type:"", // comparaison type (like, =, <, > ...)
        name:"", // name of the column
        value:"" // value to check
    }],
    fields:"", // list of the selected columns separated by a comma, default *
    order:"", // all mysql order possibilities
    offset:0, // offset to use with limit to get the good range
    limit:10 // Number of desired result, default 20
}
```

http://localhost/api/[model]+[modeln]/create
[Api#create](https://corentin-begne.github.io/phalconTool/docs/ApiController.html#method_createAction)  
No parameters are required but it will check if all null field are set  

```javascript
{ // all column_name => value
    name:""
}
```

http://localhost/api/[model]+[modeln]/update  
[Api#create](https://corentin-begne.github.io/phalconTool/docs/ApiController.html#method_updateAction)  
The primary key column is required  

```javascript
{
    id:1 // primary key
}

```

http://localhost/api/[model]+[modeln]/delete
http://localhost/api/getType
http://localhost/api/complete


<u><b>Example :</b></u>

**helpers/robot.js [js]**

```javascript
var RobotHelper;
(function(){
    "use strict";
    RobotHelper = function(cb){
        var that = this;
        extendSingleton(RobotHelper);

        require([
            "bower_components/cb-models/action"
        ], loaded);

        function loaded(){
            ActionModel.getInstance(loadedAction);            

            function loadedAction(instance){
                that.action = instance;
                if(isDefined(cb)){
                    cb(that);
                }
            }
        }
    };

    RobotHelper.getInstance = function(cb){
        if(isDefined(cb)){
            getSingleton(RobotHelper, cb);
        } else {
            return getSingleton(RobotHelper);
        }
    };

    RobotHelper.prototype.create = function() {
        var that = this;

    }; 

    RobotHelper.prototype.update = function() {
        var that = this;

    };          

    RobotHelper.prototype.delete = function() {
        var that = this;

    };   

    RobotHelper.prototype.find = function() {
        var that = this;
        
    };
})();
```