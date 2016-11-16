`checkForNew.js` - This file gets all rows from our user table, and executes `phantomjs ./script.js username password classes` for each one. We need to set this to be on a cronjob.

`script.js` - This takes in three command line arguments and gets the current data for each class for that user. We need to add a couple different functionalities here:

1. Save the links each time you go to a new class (also use existing links in the db to avoid scraping each time)

2. For each user, if there is a change detected, make the change in the DB and also mark an `updated` flag to be true (need migration for this as well)

3. Protection against if a user provides a bad password

`sendOutNotifs.js` - Doesn't exist yet. But, we should make another cronjob that goes through our db and looks for the `updated` flag as `true`, and then notifies those users.