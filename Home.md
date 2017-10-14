# Welcome to the Forceea wiki!

The new version 1.1 is under development! The main class (FObject) has reached 3462 lines and is growing.. Many interested things will be present in this version.

There will be random male and female **first and last names**, using the SDDL commands

`random type(firstname) group(a)` or `random type(lastname) group(a)`.

Of course we'll have **addresses** with street, postal code, city, state and country real sample data, having a specific language and multiple locality settings.

For example, for streets we'll have the SDDL commands:

`random type(street) group(mailing) numberposition(start)`

or

`random type(street) group(mailing) numberposition(end)`

and for the other fields:

`random type(postalcode) group(mailing)`

`random type(city) group(mailing)`

`random type(state) group(mailing)` and

`random type(country) group(mailing)`

The `group ` parameter will group related fields together.

Hopefully this release will have **dependent picklists**. The code belongs to Nethaneel Edwards (he works at Google) and if I manage to make it work with Forceea, it'll be a really great feature.

You can see the new features in the **Projects** section.

Any comment is welcome!


