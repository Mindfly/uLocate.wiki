Hello Open Source Umbraco friends, 

**First, the groveling...**

I write this message to you with some sheepish embarrassment, but it has to be done. 

How did uLocate get to this sorry state? Well, I could give all manner of excuses with a long storyline... but suffice it to say, my lack of expertise in this area, combined with tight deadlines and shifting feature needs has resulted in a meandering codebase and abysmally slow performance. 

I take full responsibility for this, and am specifically referring to the "back-end" code. The work done on the Umbraco UI portion is outside of this shame, and was not written by myself at all.

So I am hereby humbling asking for serious assistance with this project. It has the potential to be great - but not if driven by solely by myself at this time. 

**What does it need?**

It needs fresh eyes on the architecture. I am pretty sure the database structure of 4 tables is the right choice to allow the functionality of defining custom Location types, but I'm sure that the code that is pulling the data from those tables, and creating objects could be vastly improved. Also, I think moving towards a simpler architecture is a necessity.

My vision for the project is to have code which can pull the data from the DB tables and construct "Location" objects with some speed, and possibly cache those ready-to-use objects for (even faster) later use. The geospatial querying does happen on the SQL-side, and the current structure of queries being constructed dynamically via code could probably be made more efficient as well. It seems that having some sort of "LocationService" to query and utilize the location objects would be the way to go, and I have started tacking on things like that, but am convinced it has just made a bigger mess of things.

So, I know what this SHOULD be, and not all the code is total crap (the dynamic import is actually working pretty well, for instance), but I'm not sure how to shift the code to a leaner, cleaner, faster form.

I need some clever collaborators - maybe you?

Thanks in advance, 

~Heather