###Description

This hook allows developers to modify a specific Dash action. Dash actions are requests from the Library Dashboard to modify the library in some way. This hook could be used to add a custom Dash action.

###Context

To access the Library Dashboard users must be at the minimum a [[librarian|Librarians]] and thus logged in as a WordPress user. No [nonce](https://codex.wordpress.org/WordPress_Nonces) validation has yet happened as nonces are specific to the Dash page they came from.
