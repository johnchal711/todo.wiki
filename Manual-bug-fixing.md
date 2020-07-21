Two bugs were  found during the manual bug fixing and are described below:
1.	Spelling mistake:
Location: js/controller.js (line 95)
`Controller.prototype.adddItem = function (title) {`
**Fix:**
 Controller.prototype.addItem = function (title) { 
2.	Associated label to the input with a class:
Location: index.html, (line 16)
<input class="toggle-all" type="checkbox">
**Fix:**
 <input class="toggle-all" type="checkbox" id="toggle-all">
