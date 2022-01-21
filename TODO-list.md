# Version 1.0 - Monitoring only (will always be free to use)

## Completed
* Embed /templates into the application instead of having a separate directory for html templates.
* Add estimated coin total for today
* Add support for telegram notifications in case a miner goes offline, with a configurable delay before notification is sent
* Update how config is setup to make it clear that Wallets functionality is separate from Miner monitoring
* Add an option in the web UI to remove inactive miners from the list manually (currently they persist forever) 
* Make the telegram bot a little friendlier with a greeting that gives you usage instructions 
* Make autorefresh for web UI time configurable via config (or allow it to just be turned off)
* Rewrite/reformate readme to make it easier to use
* Show how long mining worker has been offline when it is marked as offline in web ui
* Improve KH/MH/GH display formatting
* Add version string
* Add daily/weekly/months dollar earnings section via coingecko price lookup
* General code cleanup and fixing to follow golang best practices (not visible to the user)

## Pending (in order of current precedence)
### Proposed Work
* Make the delay between a miner going offline and the telegram notification being sent configurable separately from it being displayed as offline in the UI.
* Check for race conditions, update code to ensure they can't happen (not that I've _seen_ them yet)
* Make the miner removal popup into a proper modal instead of an ugly .js "confirm"
* Add basic auth support for the web page and the miner requests to the monitor
* Make error handling in program better (not really a user visible change)
* Cleanup and make console output nicer
* Make UI nicer with collapsible sections or tabs
* Add support for pool Miner statistics (if possible...?)
* Add support for wallet balance for imported watch-only addresses
* Add graphs to UI showing coins per hour and day.
* Use TLS.

# Version 2.0 - Monitoring and Remote Management (Once version 1.0 features are complete -- will be a paid version)
## Pending
### Proposed Features
* Remotely restart miners.
* Remotely manage miner config (eg GPU parameters, solo or pool, address to mine to). 
* Remotely manage and deploy new versions of DynMiner executable and the associated .cl file to miners.
