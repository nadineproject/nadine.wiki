# Moving Main Nadine Model

I've been wanting to remove some legacy cruft for a long time but it's ugly and the migration isn't all that easy.  The goal is to move staff/models.py to nadine/models.py to follow current Django conventions.  This is tricky because the table names are based on the model so they all need to be renamed.  Further complicating things is that the order must be precisely right.

Now that all is said and done it's clear this was not the way to go about this migration, but it's done.  I'm happy to walk anyone through these steps if there is in fact someone out there using Nadine in production. --Jacob

## Step-by-step guide to this migration

### Upgrade Django to 1.7.4

There are a few bug fixes in this version of django that we will need further down the road.

`pip install django==1.7.4 --upgrade`

### Go back to the last staff model

We need to start with the code that still has staff.models since that is what your database is expecting.  I did this by creating a new clone in /tmp and copying over my local_settings.py file.  

`cd /tmp`

`git clone git@github.com:nadineproject/nadine.git`

`cd nadine`

`git checkout 23f5101d98d91cbba13422615f6460a92c544814`

`cp ~/Code/nadine/nadine/local_settings.py nadine`

You should be able to run the server and everything should work.  Your model and your database are in sync with the old staff.model way of doing things.

### Migrate!  

`./manage.py migrate`

At this point all the table names are changed and nothing will work.

### Go back to HEAD and finish the migration

`cd ~/Code/nadine`

`git pull`

`./manage.py migrate --fake`

### Reconnect your Member Tags

Changing the app name causes all of the member tags to have the wrong content type.  You need to update the table to the new content type.  I'm sure there is a nice slick way to do this in a migration but this SQL works for me.

`psql`

`update taggit_taggeditem set content_type_id = (select id from django_content_type where app_label='nadine' and name = 'member');`

## Troubleshooting

I ran in to a few hang-ups along the way and it was usually related to old .pyc files laying around.  Clean all those out to make sure you are executing the code you think you are.  Since we are in the weeds here, Django doesn't always do what you would expect and clean up for you.  