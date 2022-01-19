* Add estimated coin total for today -- DONE
* Add support for telegram notifications in case a miner goes offline, with a configurable delay before notification is sent -- DONE
* Update how config is setup to make it clear that Wallets functionality is separate from Miner monitoring -- DONE
* Add an option in the web UI to remove inactive miners from the list manually (currently they persist forever) -- DONE

* Improve KH/MH/GH display with standard format (X.XX for format) assuming anyone in the world ever gets up to GH :)
* Show how long mining worker has been offline when it is marked as offline in web ui
* Add basic auth support for the web page and the miner requests to the monitor
* General code cleanup and fixing to follow golang best practices (not visible to the user)
* Rewrite/reformate readme to make it easier to use
* Add UI option to web interface to allow enable/disable autorefresh with countdown to next refresh
* Make UI nicer with collapsible sections or tabs
* Add graphs to UI
* Add support for pool Miner statistics.
* Add support for wallet balance for imported watch-only addresses
* Embed /templates into the application instead of having a separate directory for html templates.
* Use TLS
* Add /configure endpoint for ease of initial setup (maybe)
