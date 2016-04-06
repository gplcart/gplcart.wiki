In this tutorial you'll learn how to write a module for your GPL Cart store. The first step is to choose a short name for your module. The short name will be used as a default module ID, must contain only lower-case letters and underscores. Let's name it, for example `example`

1) Create a folder and a base module class under `/system/modules`

You'll get the following structure: `/system/modules/example/Example.php`. `Example.php` has the same name as its wrapping folder except the firts letter which is capitalized according to PSR-0 standard

2) Add some code

`Example.php` must contain one class `Example`. The class must contain public method `info()`. This method must return an array of module information (version, core etc.) and some optional settings.

[See an example](https://gist.github.com/gplcart/c538bbb4150228831ea9ad276c953e3f)

That's it! You just created a blank module that actually does nothing but should be at least visible on `admin/module`