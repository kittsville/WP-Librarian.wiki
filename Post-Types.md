WP-Librarian uses four [custom Post Types](http://codex.wordpress.org/Post_Types) at its core:

Name | Internal Name | Description
--- | :---: | ---
[[Items]] | `wp_lib_items` | Physical _items_ in the Library's inventory. 1 book = 1 item
[[Members]] | `wp_lib_members` | A patron of Library. They are allowed to borrow Items
[[Loans]] | `wp_lib_loans` | The borrowing of an Item by a Member
[[Fines]] | `wp_lib_fines` | The fining of a Member for an Items late return