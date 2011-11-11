## Change Passwords

Remember, the default user is "snorby@snorby.org" and the password is "snorby". You'll want to change this immediately after installation.

Login to your Snorby instance and go to "Settings". You'll be prompted for your name, email, password.

Finish by clicking Update Settings.

## Unknown Password

If you lock yourself out of Snorby, you can restart it via the database.

The following resets the Administrator password to "snorby".
<pre>UPDATE users SET encrypted_password = "$2a$10$UV6KntR7lkCuDSod7hmD9.MLqQ84lucBVi4kI4AobZx.z7WjySWnm", password_salt = "$2a$10$UV6KntR7lkCuDSod7hmD9." WHERE name = "Administrator";</pre>

[[Back to Snorby E-Book|Snorby E-Book]]