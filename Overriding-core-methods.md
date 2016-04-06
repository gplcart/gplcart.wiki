Overriding - yet another cool feature that enables developers to completely change almost all core methods from a module without touching source files!

All you need - just create a module containing `override` directory and put there a class that extends an existing one keeping the file hierarchy.

Example:
You want to override controller method `core\controllers\admin\Dashboard:dashboard()` from module `example`

Put `DashboardOverride.php` in `override/core/controllers/`

and write:

    class DashboardOverride extends Dashboard
    {
       // Constructor etc...

        public function dashboard()
        {
            $this->setMessage('Hello! I'm custom message from overridden method!');
            
            parent::dashboard(); // Keep default stuff, we just want to add a message...
        }
    }

Enable the module, go to `/admin` and you'll see the message from overridden method.

Pretty cool, huh?