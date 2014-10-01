## Change Passwords

Remember, the default user is "snorby@snorby.org" and the password is "snorby". You'll want to change this immediately after installation.

Login to your Snorby instance and go to "Settings". You'll be prompted for your name, email, password.

Finish by clicking Update Settings.

## Unknown Password

### Database Method.
If you lock yourself out of Snorby, you can restart it via the database.

The following resets the Administrator password to "snorby".
<pre>UPDATE users SET encrypted_password = "$2a$10$UV6KntR7lkCuDSod7hmD9.MLqQ84lucBVi4kI4AobZx.z7WjySWnm", password_salt = "$2a$10$UV6KntR7lkCuDSod7hmD9." WHERE name = "Administrator";</pre>

### Rails Console Method
Step 1.

Note: your method of launching rails console in production may be significantly different.
```shell
/usr/local/www/snorby/$> script/rails c
```

-or- 

```shell
/usr/local/www/snorby/$>  sudo -u www RAILS_ENV="production" bundle exec script/rails c
```

Step 2.
Using rails console to reset user's password.

```ruby
u = User.find_by_email("foo@bar.com")
u.password="NewUnencryptedPassword123"
u.password_confirmation="NewUnencryptedPassword123"
u.save
```
### Default Snorby Password

As a reference the snorby administrator is inserted via a datamapper database rake seed task `db/seeds.rb`.

```ruby
User.create(:name => 'Administrator', :email => 'snorby@snorby.org', :password => 'snorby', :password_confirmation => 'snorby', :admin => true)
```

[[Back to Snorby E-Book|Snorby E-Book]]