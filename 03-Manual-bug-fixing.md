Three bugs were  found during the manual bug fixing and are described below:<br>
1. Spelling mistake:<br>
Location: js/controller.js (line 95)<br>
`Controller.prototype.adddItem = function (title) {`
**Fix:**<br>
 `Controller.prototype.addItem = function (title) { `
2. Associated label to the input with a class:<br>
Location: index.html, (line 16)<br>
`<input class="toggle-all" type="checkbox">`<br>
**Fix:**<br>
 `<input class="toggle-all" type="checkbox" id="toggle-all">`<br>
3.  ID is not unique<br>
Location store.js  (line 97)<br>
Fix:<br>
`	// *********** START EDIT****************`<br>
    `// - Only generate an ID if needed - moved into else block below.`<br>
    `// Generate an ID`<br>
    `// var newId = '';`<br>
    `// var charset = '0123456789';`<br>
    `// for (var i = 0; i < 6; i++) {`<br>
    `//   newId += charset.charAt(Math.floor(Math.random() * charset.length));`<br>
    `// }`<br>
    `// **************** END EDIT ******************`<br>
	// If an ID was actually given, find the item and update each property
		if (id) {
			for (var i = 0; i < todos.length; i++) {
				if (todos[i].id === id) {
					for (var key in updateData) {
						todos[i][key] = updateData[key];
					}
					break;
				}
			}
		localStorage[this._dbName] = JSON.stringify(data);
			callback.call(this, todos);
		} else {
      //  *********** START EDIT****************
      // - Assign an ID
      // - Id can be generated in a safer (unique) and faster manner  using new Date().getTime()  
      var newId = new Date().getTime();
      // **************** END EDIT ******************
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
