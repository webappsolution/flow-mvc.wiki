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
                 // the result and fault handlers are passed in as callbacks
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

In FlowMVC, we've created AsyncToken and Responder classes that make using the library for RPC operations feel very familiar to the code you write in a Flex application. We've also provided AbstractController, AbstractService, AbstractServiceMock, and AbstractEvent classes as convenience class that you override to facilitate use of the framework. These classes further help to abstract some of the underlying complexities into familiar Flex-like patterns.


Here we have an example of using the AbstractController in a concrete example within the [CafeTownsend Project](https://github.com/WebAppSolutionInc/sencha-cafe-townsend)

```js
/**
 * The AuthenticationController acts like a service controller with asynchronous callback methods for successful
 * and failed authentication service calls.
 */
Ext.define("CafeTownsend.controller.AuthenticationController", {
    extend: "FlowMVC.mvc.controller.AbstractController",

    requires: [
        "CafeTownsend.event.AuthenticationEvent",
        "FlowMVC.mvc.service.rpc.Responder"
    ],

    inject: [
        "authenticationService",
        "employeeStore",
        "logger"
    ],

    ...

```

Note that we're injecting the AuthenticationService into the class. Here is the initial definition of that class along with it's exposed authenticate method:

```js
/**
 * The authentication service object. Contains concrete Ajax calls.
 */
Ext.define("CafeTownsend.service.AuthenticationService", {
    extend: "FlowMVC.mvc.service.AbstractService",

    inject: [
        "logger"
    ],

    /**
     * The login ajax service call. Hits a json service and handles the success and fault accordingly.
     *
     * @param {String} username The username being authenticated.
     * @param {String} password The password being authenticated.
     */
    authenticate: function(username, password) {
        this.logger.debug("authenticate: username = " + username + ", password = " + password);

        var deferred = Ext.create("Deft.promise.Deferred");
        var me = this;

        Ext.Ajax.request({
            url: "data/login-success.json",
            method: "post",
            params: {
                j_username: username,
                j_password: password
            },

            success: function(response) {
                this.logger.debug("authenticate.success");
                me.success(response, deferred);
            },

            failure: function(response) {
                this.logger.debug("authenticate.failure");
                me.failure(response, deferred);
            }
        });

        return deferred.promise;
    },

    ...

```

Here the call to the authenticate function in the service is made within the controller login function. Note that the callbacks for success and failure are passed in just like in the Flex version:

```js
    /**
     * Performs authentication by using the referenced service and sets up the service success and failure
     * callback handlers.
     *
     * @param {String} username The username being passed to authenticate the user.
     * @param {String} password The password being passed to authenticate the user.
     */
    login: function(username, password) {
        this.logger.debug("login: username = " + username + ", password = " + password);

        this.executeServiceCall(this.authenticationService, this.authenticationService.authenticate, [username,   password], this.loginSuccess, this.loginFailure, this);
    },

    /**
     * Handles the successful login service call and takes the response data packet as a parameter.
     * Fires off the corresponding success event on the application-level event bus.
     *
     * @param {Object} response The response data packet from the successful service call.
     */
    loginSuccess: function(response) {
        this.logger.info("loginSuccess");

        // The server will send a token that can be used throughout the app to confirm that the user is authenticated.
        this.setSessionToken(response.sessionToken);

        var evt = Ext.create("CafeTownsend.event.AuthenticationEvent", CafeTownsend.event.AuthenticationEvent.LOGIN_SUCCESS);
        this.eventBus.dispatchGlobalEvent(evt);
    },

    /**
     * Handles the failed login service call and takes the response data packet as a parameter.
     * Fires off the corresponding failure event on the application-level event bus.
     *
     * @param {Object} response The response data packet from the failed service call.
     */
    loginFailure: function(response) {
        this.logger.warn("loginFailure");

        this.resetSessionData();

        var evt = Ext.create("CafeTownsend.event.AuthenticationEvent", CafeTownsend.event.AuthenticationEvent.LOGIN_FAILURE);
        this.eventBus.dispatchGlobalEvent(evt);
    }

```

Using [Sencha's DelayedTask](http://docs.sencha.com/touch/2-1/#!/api/Ext.util.DelayedTask) class, we've FlowMVC provides a simple AbstractServiceMock class that users can extend for mocking when back end services are not readily available.

Since the AbstractServiceMock extends the AbstractService class, all of the features of that class are exposed to the user. The class allows a user to test a successful or unsuccessful service call using the following methods:

```js
    /**
     * Used by mock services to call a successful mock service callback with a time delay to mimic network traffic.
     *
     * @param {*} response Contains the data packet from the successful service response.
     * @param {Number} delayInMilliSeconds The number of milliseconds to delay the mock service callback.
     */
    delayedSuccess: function(response, delayInMilliSeconds)


    /**
     * Used by mock services to call a failed mock service callback with a time delay to mimic network traffic.
     *
     * @param {*} response Contains the data packet from the failed service response.
     * @param {Number} delayInMilliSeconds The number of milliseconds to delay the mock service callback.
     */
    delayedFailure: function(response, delayInMilliSeconds)
```

Following is an example usage of mocking for success in the authenticate function of the AuthenticationServiceMock class:

```js
    /**
     * The mock login service call.
     *
     * @param {String} username The username being authenticated.
     * @param {String} password The password being authenticated.
     */
    authenticate: function(username, password) {
        this.logger.debug("authenticate: username = " + username + ", password = " + password);

        if(
            (password == "a") ||
            (password == "deftjs") ||
            (password == "password") ||
            (password == "qwerty")
            ) {

            var response = {
                success: true,
                sessionToken: "qwerty1234567890",
                user: {
                    firstName:"Brian",
                    lastName:"Riley"
                }
            };

            return this.delayedSuccess(response);
        }
        else {

            var response = {
                success: false
            };

            return this.delayedFailure(response);
        }
    },
```

Switching between mock or non-mock implementations is simply a matter of a change in the Deft.Injector.configure function:

```js
   // Configure the DeftJS IoC container
    Deft.Injector.configure({

        ////////////////////////////////////////////
        // AUTHENTICATION
        ////////////////////////////////////////////
        // authenticationService: "CafeTownsend.service.AuthenticationService",
        authenticationService:  "CafeTownsend.service.mock.AuthenticationServiceMock"
    })

```