# Welcome to the Forceea wiki!

The new version 1.1 is under development, with many interesting new features.

There will be random male and female **first and last names**, using the SDDL commands

`random type(firstname) group(a)` or `random type(lastname) group(a)`.

Of course we'll have **addresses** with street, postal code, city, state and country real sample data, having specific language and locality settings.

For example, for streets we'll have the SDDL commands:

`random type(street) group(mailing)`

`random type(postalcode) group(mailing)`

`random type(city) group(mailing)`

`random type(state) group(mailing)`

`random type(country) group(mailing)`

The `group` parameter will group related fields together.

New scripts will generate random date and datetime values with more flexibility. These SDDL scripts are:
`random type(date) from(DATE) to(DATE)`
`random type(datetime) from(DATE) to(DATE)`

which will replace the old `random from(DATETIME) to(DATETIME)` script.

You can see the new features in the **Projects** section.

Any comment is welcome!


