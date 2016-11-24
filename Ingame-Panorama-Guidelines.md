# Mouse wheel blocking
_Note that blocking is simple check if mouse position is inside of panel rectangle. It also checks if panel visible or not._

***

Firstly, make a shortcut to Util library
```js 
var util = GameUI.CustomUIConfig().Util;
```
Then use this for every panel that needs to block mouse wheel:
```js 
// Root panel, be careful as usually root panel is stretched to whole screen
util.blockMouseWheel($.GetContextPanel());
// So it's safer to block elements individually
util.blockMouseWheel($("#changelogNotification"));
```
