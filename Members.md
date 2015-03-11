Members are the [WordPress Post Type](http://codex.wordpress.org/Post_Types) used to represent patrons of the library.

Members are capable of borrowing [[Items]] (books) from or donating items to the library. Borrowing an item from the library creates a [[Loan]]. If the item is returned late the librarian can choose to [[fine|Fines]] the member.

Members can only be viewed on the front-end by logged in [[Librarians]] or [[Library Admins]] as part of the loan status displayed by Items. Members can be viewed on the back-end on the admin post table at `/wp-admin/edit.php?post_type=wp_lib_members` or from their management page on the [[Library Dashboard]].