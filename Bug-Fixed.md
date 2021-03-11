### A bug which not allows adding new todos to the list (simple typo bug).

LOCATION: controller.js line 95

`Controller.prototype.adddItem = function (title) {`

has been changed into


![bug 1 fixed](https://github.com/Ojay-webspecialist/Todo-List-App/blob/master/screenshots/bug_one_fixed.png)


***

### The bug may lead to the potential conflict between duplicate IDs (ID for new todos has been generated randomly which could lead to create duplicated IDs).
LOCATION: store.js starting from line 84

`var newId = "";
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}`

has been changed into 

![bug_2_fixed](https://github.com/Ojay-webspecialist/Todo-List-App/blob/master/screenshots/bug_2_fixed.png)

***


### Console log displayed a message when the user deletes todo (unnecessary code and console log).
LOCATION: controller.js starting from line 165

`items.forEach(function(item) {
  if (item.id === id) {
    console.log("Element with ID: " + id + " has been removed.");
  }
);`

Piece of code has been removed

***
