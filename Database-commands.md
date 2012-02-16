# Reset Metrics Calculations

<pre>bundle exec rake snorby:soft_reset</pre>

# Hard Database Reset

Drop the database and recreate the schema. This will destroy events, *users*, etc. Everything that's stored in the database.

<pre>bundle exec rake snorby:hard_reset</pre>

[[Back to Snorby E-Book|Snorby E-Book]]