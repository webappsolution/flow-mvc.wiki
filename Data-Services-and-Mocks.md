[Back to Wiki Home](https://github.com/WebAppSolutionInc/flow-mvc/wiki)


FlowMVC follows in the spirit of MVCS (MVC with Services) when it comes to the architecture of the responsibility of the Controller layer. What this means is that there is a separation of concerns that splits out some of the functionality of the Controller, specifically, the interface to the remote services. 
This separation creates a layer that is specifically concerned with the interactions with the server layer. While this might seem an extra step to some (why not just allow the Controller to handle this duty) it follows good design principles based on separation of concerns. With this separation, we can easily create Services that interact with a dev environment or production or with a mock if needed. The Controller will not have to change based on which backend the application is talking to since there is an API on the communications between the Controller and the Service.

In the Flex world, setting up a call to a remote service can be done in different ways both in AS and MXML.  Here's a fairly typical example of a Service class in AS you might see using an injected service configured elsewhere. 


```js
   public class SomeService implements ISomeService
   { 
            // an existing Remote Object injected by your favorite DI framework
            [Inject]
            public var ro:SomeRemoteObject; 

            public function execute(parameters:Object, resultCallBack:Function, faultCallBack:Function):void {
                var token:AsyncToken = this.ro.send(parameters);
                token.addResponder(new AsyncResponder(resultCallBack,faultCallBack));
            }

    }

```

A typical Flex Controller class that uses this Service might look like this:

```js
    public class SomeController
    {

            // your service injected by your favorite DI framework
            [Inject]
            public var service:ISomeService;

            public function execute(someData:Object):void
            {
                 this.service.execute(someData, this.httpResult, this.httpFault);
            }

            public function httpResult(event:ResultEvent):void {
                var result:Object = event.result;
                //Do something with the result.
                ...
            }

            public function httpFault(event:FaultEvent):void {
                var faultstring:String = event.fault.faultString;
                Alert.show(faultstring);
            }
    }
```


