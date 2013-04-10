[Back to Wiki Home](https://github.com/WebAppSolutionInc/flow-mvc/wiki)

#Passive View


"A screen and components with all application specific behavior extracted into a controller so that the widgets have their state controlled entirely by controller. A Passive View handles this by reducing the behavior of the UI components to the absolute minimum by using a controller that not just handles responses to user events, but also does all the updating of the view. This allows testing to be focused on the controller with little risk of problems in the view."
  [Fowler](http://martinfowler.com/eaaDev/PassiveScreen.html)


The true beauty to the Passive View, is that there is should be no functional code in the view. This allows the design side of the house to do their thing while the dev side of the house does theirs. This obviously simplifies test coverage and facilitates swapping of views.

In FlowMVC, we use Mediators as the view controller. We've provided the AbstractMediator class to abstract some common functionality into a lifecycle pattern the Mediator goes through. The class extends Deft.mvc.Controller. 
 * The mediator essentially fulfills the passive view pattern for a given view -- acts like a view controller,
 * We chose to use the suffix Mediator simply to distinguish it from application controllers that interact with
   services and models.
 * It handles view events, typically generated from user gestures, manipulates the view with animations, transitions,
   and/or dynamically building components within the view, and works with the view's API (again with events)
   but also by way of getters and setters in order to bind data to and from the view.

