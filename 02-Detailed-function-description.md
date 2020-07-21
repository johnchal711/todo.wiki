# **Detailed function description.**
In the **Controller**, we have the following functions :<br>
**Controller Object**<br>
– it takes the model and view and acts as the controller between them,
it has to parameters the model and the view object<br>
* setView (Loads and initializes the view).<br>
* showAll (it gets all items and displays them in the todo-list).<br>
* showActive (it renders all tasks that are not  uncompleted).<br>
* showComplited(it renders tasks that are completed).<br>
* addItem (it creates a new task and save it by adding an ID).<br>
* editItem (it starts editing mode of the task by matching it with the ID).<br>
* editItemSave (it successfully edit an item and save the change by using the correct ID).<br>
* editItemCancel (it cancels the item editing mode).<br>
* removeItem (it removes an  an item from the list and it stores it by using the items ID as a parameter.<br>
* removeCompletedItems (it removes all completed tasks).<br>
* toggleComplete (it gives ID and updates the state of the task whether t is completed or uncompleted).<br>
* toggleAll (it changes the state of the tasks: on/off and the completeness of models).<br>

**Model**<br>
The model object(function model) it creates a new instance of the model and it connects it with the storage the parameters used is storage object.
* create (it creates a new model and saves it).<br>
* read (it Finds and returns a model in storage. If no query is given it'll simply return everything.).<br>
* update (it updates a model, by giving it a unique ID).<br>
* remove (it removes a model from storage).<br>
* removeAll (it removes all data from storage).<br>
* getCount (it returns a count of all todos).<br>

**View** <br>
The View object abstracts away the browser's DOM completely.  It has two simple entry points:<br>
* bind (takes a todo application event and registers the handler),<br>
* render (renders the given command with the options).<br>

**Storage **<br>
The Storage Object it Creates a new client-side storage object and will create an empty collection if no collection already exists.<br>

**Helpers**<br>
A collection of helper methods  <br>

**Template**<br>
It delivers functions Sets up defaults for all the Template methods such as a default template to display list items,  Displays a counter of how many to-dos are left to complete, Updates the text within the "Clear completed" button and escape characters.<br>