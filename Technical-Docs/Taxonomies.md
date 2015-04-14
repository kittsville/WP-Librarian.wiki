WP-Librarian uses two [taxonomies](http://codex.wordpress.org/Taxonomies) to enhance [[Item|Items]] information. The taxonomies are registered to the Item post type and, as such, cannot be used with any other post type.

Name | Internal Name | Description
--- | :---: | ---
Author | `wp_lib_author` | The creators of items, such as the author of a book
Media Type | `wp_lib_media_type` | What kind of object the Item is, such as a book/CD/DVD. This affects what meta is allowed to be saved for an item.
