# Reset Metrics Calculations

<pre>bundle exec rake snorby:soft_reset</pre>

# Hard Database Reset

Drop the database and recreate the schema. This will destroy events, *users*, etc. Everything that's stored in the database.

<pre>bundle exec rake snorby:hard_reset</pre>

# Drop False Positives (complex pruning)

```shell
RAILS_ENV=production rails c
```
 
Remove 1000 Events at a time false positives only.
 
```ruby
 while Event.all(:classification_id => 8).count > 0 do
   trimdb = Event.all(:classification_id => 8, :limit => 1000, :order => :timestamp.asc)
   trimdb.destroy!
 end
```
 
Recalculate Statistics
 
```shell
$> bundle exec rake snorby:soft_reset
```
[[Back to Snorby E-Book|Snorby E-Book]]