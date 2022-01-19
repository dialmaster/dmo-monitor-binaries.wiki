## COMPLETED
* Add estimated coin total for today -- DONE
* Add support for telegram notifications in case a miner goes offline, with a configurable delay before notification is sent -- DONE
* Update how config is setup to make it clear that Wallets functionality is separate from Miner monitoring -- DONE
* Add an option in the web UI to remove inactive miners from the list manually (currently they persist forever) -- DONE
* Make the telegram bot a little friendlier with a greeting that gives you usage instructions -- DONE
* Make autorefresh for web UI time configurable via config (or allow it to just be turned off) -- DONE
* Rewrite/reformate readme to make it easier to use -- DONE

## PENDING
* Make error handling in program better (not really a user visible change)
* Make the delay between a miner going offline and the telegram notification being sent configurable separately from it being displayed as offline in the UI.
* Make the miner removal popup into a proper modal instead of an ugly .js "confirm"
* Improve KH/MH/GH display with standard format (X.XX for format) assuming anyone in the world ever gets up to GH :)
* Show how long mining worker has been offline when it is marked as offline in web ui
* Add basic auth support for the web page and the miner requests to the monitor
* General code cleanup and fixing to follow golang best practices (not visible to the user)
* Make UI nicer with collapsible sections or tabs
* Add graphs to UI
* Add support for pool Miner statistics.
* Add support for wallet balance for imported watch-only addresses
* Embed /templates into the application instead of having a separate directory for html templates.
* Use TLS
* Add /configure endpoint for ease of initial setup (maybe)
