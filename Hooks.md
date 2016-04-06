Hooks are methods (functions) which are executed when some condition is encountered, e.g. some methods are called or some event happens. Hooks are implemented by modules in their base classes. Every hook method MUST be public and prefixed with `hook`

GplCart's core contains handreds of predefined hooks allowing you to change almost every part or behavior in your site without hacking

Some of cases when you can use hooks:

* Add/change an existing page
* Add/change user redirects
* Add/change user notifications
* Change order calculation rules
* Change checkout workflow
* Change product prices

...many other things

[List of predefined core hooks](https://github.com/gplcart/gplcart/wiki/Predefined-core-hooks)