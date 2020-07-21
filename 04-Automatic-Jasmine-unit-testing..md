In this Jasmine unit testing, it was required to add some tests to already written ones.<br>
The new tests are below:<br>
**1.  line 62**<br>
` it('should show entries on start-up', function () { `<br>
 the ‘todo’ array should be empty at start.<br>
**2. line 86 , new line 98**<br>
`it('should show active entries', function () {`<br>
 thasks that are completed  must be set to false (completed = false).<br>
**3. line 90 new line 117**<br>
 `it('should show completed entries', function () {`<br>
   thasks that are completed  must be set  to true (completed = true).<br>
**4. line 137 new line 177**<br>
`'it('should highlight "All" filter by default', function () {`<br>
 sets 'all' as default, takes total count, even if it's empty.<br>
**5. line 141 new line 190**<br>
 `it('should highlight "Active" filter when switching to active view', function () {`<br>
sets 'all' as active.<br>
**6. line 146  new line 204**<br>
 `it('should toggle all todos to completed', function () {`<br>
 update all tasks as completed (model component);<br>
**7.	line 150 new line 220**<br>
`it('should update the view', function () {`<br>
 update tasks as completed (model component);<br>
**8.	line 156 new line 238**<br>
` 'it('should add a new todo to the model', function () {'`<br>
 add new task to the list;<br>
**9. line 196 new line 288**<br>
` it('should remove an entry from the model', function () {`<br>
remove todo task (model component), empty array.<br>
