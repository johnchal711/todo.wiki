Three bugs were  found during the manual bug fixing and are described below:<br>
_**1. Spelling mistake:**_<br>
Location: js/controller.js (line 95)<br>
`Controller.prototype.adddItem = function (title) {`<br>
**Fix:**<br>
 `Controller.prototype.addItem = function (title) { `<br>
_**2. Associated label to the input with a class:**_<br>
Location: index.html, (line 16)<br>
`<input class="toggle-all" type="checkbox">`<br>
**Fix:**<br>
 `<input class="toggle-all" type="checkbox" id="toggle-all">`<br>
_**3.  ID is not unique.**_<br>
Location store.js  (line 97)<br>

    // - Only generate an ID if needed - moved into else block below.
    // Generate an ID
       var newId = '';
      var charset = '0123456789';
          for (var i = 0; i < 6; i++) {
             newId += charset.charAt(Math.floor(Math.random() * charset.length));
          }
   
**Fix:**<br>
 code comented out- deleted

Location store.js  (line 107)<br>
There is no old code in this position<br>

**Fix:**<br>
new line is inserted 

      // - Assign an ID
      // - Id can be generated in a safer (unique) and faster manner  using new Date().getTime()
       var newId = new Date().getTime();

Location store.js  (line 138)<br>

	Store.prototype.remove = function (id, callback) {
		var data = JSON.parse(localStorage[this._dbName]);
		var todos = data.todos;
		var todoId;
		
		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id == id) {
				todoId = todos[i].id;
			}
		}

		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id == todoId) {
				todos.splice(i, 1);
			}
		}

		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, todos);
	};
<br>

**Fix:**<br>

         
         Store.prototype.remove = function (id, callback) {
		var data = JSON.parse(localStorage[this._dbName]);
		var todos = data.todos;
		
		//  *********** START EDIT****************
    	// - Redundant var
    	// var todoId;
    	// **************** END EDIT ******************

		
		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id == id) {
	     //*********** START EDIT****************
        // - Redundant var
        // todoId = todos[i].id;
        // **************** END EDIT ******************
				todos.splice(i, 1);
			}
		}
	//  *********** START EDIT****************
    // - Redundant after moving splice to above for loop
    // for (var i = 0; i < todos.length; i++) {
    //   if (todos[i].id == todoId) {
    //     todos.splice(i, 1);
    //   }
    // }
    // **************** END EDIT ******************
    localStorage[this._dbName] = JSON.stringify(data);
    callback.call(this, todos);};
