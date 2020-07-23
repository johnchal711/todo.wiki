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
**Fix:**<br>
`	// *********** START EDIT****************`<br>
    `// - Only generate an ID if needed - moved into else block below.`<br>
    `// Generate an ID`<br>
    `// var newId = '';`<br>
    `// var charset = '0123456789';`<br>
    `// for (var i = 0; i < 6; i++) {`<br>
    `//   newId += charset.charAt(Math.floor(Math.random() * charset.length));`<br>
    `// }`<br>
    `// **************** END EDIT ******************`<br>
	`// If an ID was actually given, find the item and update each property`<br>
		`if (id) {`<br>
			`for (var i = 0; i < todos.length; i++) {`<br>
				`if (todos[i].id === id) {`<br>
					`for (var key in updateData) {`<br>
						`todos[i][key] = updateData[key];`<br>
					`}`<br>
					`break;`<br>
				`}`<br>
			`}`<br>
		`localStorage[this._dbName] = JSON.stringify(data);`<br>
			`callback.call(this, todos);`<br>
		`} else {`<br>
      `//  *********** START EDIT****************`<br>
      `// - Assign an ID`<br>
      `// - Id can be generated in a safer (unique) and faster manner  using new Date().getTime()<br>  `
      `var newId = new Date().getTime();`<br>
      `// **************** END EDIT ******************`<br>
`//  *********** START EDIT****************`<br>
    	`// - Redundant var`<br>
    	`// var todoId;`<br>
    	`// **************** END EDIT ******************`<br>
	`for (var i = 0; i < todos.length; i++) {`<br>
			`if (todos[i].id == id) {`<br>
	     `//*********** START EDIT****************`<br>
        `// - Redundant var`<br>
        `// todoId = todos[i].id;`<br>
        `// **************** END EDIT ******************`<br>
				`todos.splice(i, 1);`<br>
			`}`<br>
		`}`<br>
`//  *********** START EDIT****************`<br>
    `// - Redundant after moving splice to above for loop`<br>
    `// for (var i = 0; i < todos.length; i++) {`<br>
    `//   if (todos[i].id == todoId) {`<br>
    `//     todos.splice(i, 1);`<br>
    `//   }`<br>
    `// }`<br>
    `// **************** END EDIT ******************`<br>
