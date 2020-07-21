# **Introduction.**
To-do-app is a task management application. The user can add, update, delete a task from the To-do-app list. 

The application has been created with Model View Controller (usually known as MVC) witch is a software design pattern commonly used for developing user interfaces that divides the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user. This kind of pattern is used for designing the layout of the page. Traditionally used for desktop graphical user interfaces (GUIs), this pattern has become popular for designing web applications. Popular programming languages like JavaScript, Python, Ruby, PHP, Java, C#, and Swift have MVC frameworks that are used for web or mobile application development straight out of the box.In our case MVC has been used to add dynamical functionality the user can add a new tasks without reloading the webpage.

# **Model**
The central component of the pattern. It is the application's dynamic data structure, independent of the user interface. It directly manages the data, logic, and rules of the application. In our case prototypes created and manage a local storage object and main app functionality like adding, updating, and deleting tasks of the list.

# **View**
Any representation of information such as a chart, diagram or table. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants. in our case it displays and manages the user interactions with the application. It uses the DOM and represents its functionality.

# **Controller**
Accepts input and converts it to commands for the model or view.
In addition to dividing the application into these components, the model–view–controller design defines the interactions between them.

The model is responsible for managing the data of the application. It receives user input from the controller.
The view means the presentation of the model in a particular format.
The controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it, and then passes the input to the model.
As with other software patterns, MVC expresses the "core of the solution" to a problem while allowing it to be adapted for each system. Particular MVC designs can vary significantly from the traditional description.
In our case, the Controller connects model and view by converting inputs from the View for the Model component.
