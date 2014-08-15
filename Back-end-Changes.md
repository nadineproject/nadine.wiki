The following are changes we'd like to see made to the back-end of Nadine in order to help with the Staff use as of January 2014:

* Fix the bug that breaks Celery when email subjects are too long
* Polish Celery so that if it ever goes down, it remembers which emails it still needs to send
* Make sure that Celery sends an alert when it goes down.
* Date-order the billing page
* Improve security on iPad (make sure you can only log in from a set of IP addresses)
* After editing member information, return to staff screen instead of admin screen
* Page with all members with their last day in (to determine if someone has been paying for membership and not coming in for a long period of time).
* Quarterly membership report generation (new members, departing members, etc.)
* Quarterly billing report generation. 
* Include a membership count on the membership graph.
* Move mailing list to Mailgun.

COMPLETED:
* Install analytics on the back end
* Here Today page.
* To Do list: New Member Orientation
* Django 1.6 upgrade
* Move over to Moe - Django + NgenX (from Apache)
* Push-button emails to individual members (welcome, new membership, etc.)
* Dig into the billing bug (2013) possibly related to the end of year.
* Dig into the billing bug (2013) that is not generating bills for new members (Dec 2013)
* Automatically remove inactive members from mailing list.
* Auto-nag email about member paperwork.
* Membership notes on individual members (life events, updates, etc. that can be updated over time)


