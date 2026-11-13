* Users
    * **General User** - login with their account, can save their general interests, can search for events and filter results, can indicate interest in event, can "RSVP", can communicate in event group chat, can report other users for misconduct in group chats
    * **Admin** - moderates group chats, reviews events few times a week to ensure there are no duplicates, can restrict or ban users, can remove inappropriate events
    * **Event Organizer** _(Future Plan)_ - posts event details, only person allowed to edit event information once it is posted (admin can still remove it), pays to have event recommended/featured

* Event Data Pipeline
    * Daily automated web scraping protocol on specific Edmonton event site
    * Structure the data and save the event name, dates, location, and original source link and add to data base
    * Database should have rules to avoid duplicates (compare name, dates, and location, if 2/3 match, set aside for admin review)
    * Events which have already passed will be removed (ideally automated, unsure how for now)
