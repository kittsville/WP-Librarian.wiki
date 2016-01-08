>[You remind me of the plugin  
>What plugin? plugin with the power  
>What power? power of voodoo](https://www.youtube.com/watch?v=dDkp7GysvbY)

Bowie (named after the musician [David Bowie](http://en.wikipedia.org/wiki/David_Bowie)) will be the first release of [[WP-Librarian Beta|Releases#beta-releases]]. Bowie will follow on from the third Alpha release [[Badger Claw|V3-Badger-Claw]]. The move from Alpha to Beta will be to reflect major changes in WP-Librarian's internals which will likely render any plugins that interact with WP-Librarian Alpha broken. The change is also partly because I ran out of names to fit with the naming conventions of the Alpha releases.

Check [the Milestone](../milestones/Beta V1 (Bowie)) to see the individual issues tied to this release.

###Added:
- Checks on activation if previous version of WP-Librarian have been installed to avoid schema issues
- Checks on activation if PHP/WordPress minimum requirements are met

###Fixed:
- Sanitised library Dash page hook
- Fixed setting of default currency symbol on first activation

###Planned Features:
- Email notifications: To avoid librarians having to regularly check the site they could instead have emails to inform them of items approaching their deadline. Emails could also be sent to members if they provided an email address. Using a 3rd party for text notifications is probably fantasy unless someone else starts contributing to this repo besides me.
