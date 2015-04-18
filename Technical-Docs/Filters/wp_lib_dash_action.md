###Description

This hook allows developers to modify all Dash actions, requests from the Library Dashboard to modify the library in some way. Besides modifying existing Dash actions, this hook could be used to add multiple new Dash actions via a `switch` statement, similar to how WP-Librarian currently handles Dash actions. If you only want to add a single custom Dash action the more specific hook [[wp_lib_dash_action_]] would be more appropriate.

###Context

To access the Library Dashboard users must be at the minimum a [[librarian|Librarians]] and thus logged in as a WordPress user. No [nonce](https://codex.wordpress.org/WordPress_Nonces) validation has yet happened as nonces are specific to the Dash page they came from.
