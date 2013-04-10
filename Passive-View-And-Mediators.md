[Back to Wiki Home](https://github.com/WebAppSolutionInc/flow-mvc/wiki)

#Passive View


"A screen and components with all application specific behavior extracted into a controller so that the widgets have their state controlled entirely by controller. A Passive View handles this by reducing the behavior of the UI components to the absolute minimum by using a controller that not just handles responses to user events, but also does all the updating of the view. This allows testing to be focused on the controller with little risk of problems in the view."
  [-Fowler](http://martinfowler.com/eaaDev/PassiveScreen.html)


The true beauty to the Passive View, is that there is should be no functional code in the view. This allows the design side of the house to do their thing while the dev side of the house does theirs. This obviously simplifies test coverage and facilitates swapping of views.

In FlowMVC, we use Mediators as the view controller. We've provided the AbstractMediator class to abstract some common functionality into a lifecycle pattern the Mediator goes through. The class extends Deft.mvc.Controller. 

 * The mediator essentially fulfills the passive view pattern for a given view -- acts like a view controller,
 * We chose to use the suffix Mediator simply to distinguish it from application Controllers that interact with
   Services and Models.
 * It handles view events, typically generated from user gestures, manipulates the view with animations, transitions,
   and/or dynamically building components within the view, and works with the view's API (again with events)
   but also by way of getters and setters in order to bind data to and from the view.

Handling of view events is done in the control configuration section of the Mediator. Here is an example where the Mediator is instructed to set up references to the controls with the itemIds of 'usernameTextField' and 'passwordTextField' as well as the control with the 'logInButton' itemId is mapped to the 'onLoginButtonClick' function. 



```js
    // set up view event to mediator mapping
    control: {
        usernameTextField:      true,
        passwordTextField:      true,
        "logInButton": {
            click: "onLoginButtonClick"
        }
    },
```

When the Sencha framework creates the class, the init function is called after the class in instantiated but before the browser is ready. At this point, we make a call to register all event listeners for the Mediator:


```js
    init: function() {
        FlowMVC.mvc.mediator.AbstractMediator.logger.debug("init");

        try {
            this.setupGlobalEventListeners();
        } catch(err) {
            FlowMVC.mvc.mediator.AbstractMediator.logger.error("init: " +
                "\n\t " +
                "Can't get access to the application property in the Controller because its undefined. " +
                "\n\t " +
                "If a concrete controller class extends this, why is this.getApplication() undefined in " +
                "AbstractMediator.init() ???");
        }
    }
```


In the AbstractMediator, the setupGlobalEventListeners functions is merely a marker indicating developer need to provide their own implementation:

```js
    /**
     * Marker method. Concrete subclasses can implement to setup listeners to the global event bus with
     * confidence that it exists.
     */
    setupGlobalEventListeners: function() {
        FlowMVC.mvc.mediator.AbstractMediator.logger.debug("setupGlobalEventListeners");
    }
```

Here is an example from the LoginMediator in the [CafeTownsend Project](https://github.com/WebAppSolutionInc/sencha-cafe-townsend). Developers simply need to add there global event listeners here.

```js
    /**
     * Sets up global event bus handlers. Called by the parent superclass during the initialization phase.
     */
    setupGlobalEventListeners: function() {
        this.callParent();
        this.logger.debug("setupGlobalEventListeners");

        this.eventBus.addGlobalEventListener(CafeTownsend.event.AuthenticationEvent.LOGIN_SUCCESS, this.onLoginSuccess, this);
        this.eventBus.addGlobalEventListener(CafeTownsend.event.AuthenticationEvent.LOGIN_FAILURE, this.onLoginFailure, this);
        this.eventBus.addGlobalEventListener(CafeTownsend.event.AuthenticationEvent.LOGOUT_SUCCESS, this.onLogoutSuccess, this);
    },
```
