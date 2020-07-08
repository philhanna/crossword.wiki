## User profiles

Beginning with version 3, the system will be multi-user.  In the
database, there will be a record in the `users` table for each user,
defined as follows:

```sql
CREATE TABLE users (
    id              INTEGER PRIMARY KEY,    -- User ID
    username        TEXT,                   -- User name
    password        BLOB,                   -- Encrypted password
    created         TEXT,                   -- Datetime this user was created
    last_access     TEXT,                   -- Datetime this user last used the system
    email           TEXT,                   -- User email
    confirmed       TEXT,                   -- Datetime email confirmed
    author_name     TEXT,                   -- Name as author
    address_line_1  TEXT,                   -- Address line 1
    address_line_2  TEXT,                   -- Address line 2, if required
    address_city    TEXT,                   -- Author city
    address_state   TEXT,                   -- Author state code
    address_zip     TEXT                    -- Author zip code
);
```

### Database

Here is a description of each field.

#### id

This is a unique integer ID for the user.  It is automatically assigned
by the database when a new user record is added.  It is the primary key
of this table, and a foreign key in most of the other tables, since all
data is kept by user.

#### username

This is the name by which the user signs in to the system.  It must be
globally unique.

#### password

This is a binary array of 32 bytes representing the
[SHA-2](https://en.wikipedia.org/wiki/SHA-2) encryption of the user's
password.  When the user signs in, their password string is encrypted
with `sha256` and compared to the one in the database.  If they match,
the sign in is successful, and the system proceeds to the main screen,
with the userid and user name stored in the session.  Otherwise,
an error message is displayed and the user must try again.

Users can change their passwords from a dialog box launched from
the user profile page.  The dialog will ask for the current password
and the new password with a second input field for confirmation.

#### created

This is the date and time the user's record was initially created
and stored in the database.  It is in ISO format, `YYYY-MM-DDTHH:MM:SS`.

#### last_access

This is the date and time the user's last signed in to the system.
It is updated at the completion of a successful login.
It is in ISO format, `YYYY-MM-DDTHH:MM:SS`.

#### email

This is the user's email address, which is entered in the
registration screen.  This field is required.  The system
will send an email to this address when the user registers,
giving them a link to a confirmation page

#### confirmed 

This is the date and time the user's email address was
confirmed.  It is in ISO format, `YYYY-MM-DDTHH:MM:SS`.

#### author_name

This is the name used by this user when they submit
a puzzle for publication.

#### address_line_1

Author's address line 1

#### address_line_2

Address line 2, if required.

#### address_city

Author's city

#### address_state

The author's two-character state code

#### address_zip

The author's zip code
