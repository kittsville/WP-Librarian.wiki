###Description

This action hook allows developers to enqueue admin-end scripts/styles before WP-Librarian enqueues its own. For front-end scripts use [[wp_lib_enqueue_scripts]]. To register scripts consider using [[wp_lib_register_scripts]].

###Context

This hook is called from [admin_enqueue_scripts](https://codex.wordpress.org/Plugin_API/Action_Reference/admin_enqueue_scripts) which is called every time an admin page is loaded.

###Parameters

`$hook`  
(String) The suffix of the current admin page. E.g. `edit.php`
