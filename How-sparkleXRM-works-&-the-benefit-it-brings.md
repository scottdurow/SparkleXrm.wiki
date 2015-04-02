### Why use SparkleXRM?

SparkleXRM is a library for building Dynamics XRM Solutions that allows you to separate your business logic code from your UI code using Script# to convert it to JavaScript that can then easily be embedded into CRM as a Web Resource. 

It achieves this by using the MVVM pattern to split the C# code from the UI of the application, allowing you to abstract and focus on specific parts of your application separately. With the addition of the JQuery UI and Knockout.js libraries for their fantastic abilities to be able to manipulate and bind data, the end result is your work is even more awesome.

If you need any more reason to use SparkleXRM in your project see the list below:

* You are not that good at client side coding
* You want to build complex applications using C# that have a UI element
* You want good structure to your application
* You want to  build a complex Client side solution but it would be too complicated
* You want to be able to split your business logic from your UI logic easily

### How it works

A basic SparkleXRM solution has a few components::

* HTML Web Resource
* View
* ViewModel
* Model

The HTML Web Resource is what is hosted in CRM. This is generally your UI also and is a large part of what is considered your View, as this is what the user sees and interacts with. There is also the View which is defined in your application and it's main method is called at the end of your Web Resource. When it is called, the View starts building your View Model to associate it as the Data Context of your View. 

All the Data Context is is what drives the View, where does that data come from? That is your View Model, it specifies what data is fed into the View, this is where you can put FetchXML for example. Once complete, it registers the ViewModel using Knockout.js. 'Registers' just means officially setting the Data Context between the View and the ViewModel, and now they are linked. 

The ViewModel then references the Model, which is the actual raw data in CRM.
