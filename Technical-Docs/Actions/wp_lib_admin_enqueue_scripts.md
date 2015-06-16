###Description

This action hook allows developers to register to enqueue admin-end scripts and styles before WP-Librarian enqueues its own. For front-end styles use [[wp_lib_enqueue_scripts]].

###Context

This hook is called from [admin_enqueue_scripts](https://codex.wordpress.org/Plugin_API/Action_Reference/admin_enqueue_scripts) which is called every time an admin page is loaded.

###Parameters

`$hook`  
(String) The suffix of the current admin page. E.g. `edit.php`
