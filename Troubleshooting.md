## Troubleshooting
You can open the rails console at anytime and interact with the Snorby environment. Below are a few helpful commands that may be useful:

Open the rails console by typing in the Snorby root directory: <pre>rails console</pre>

## Snorby Worker

You should never really need to run the below commands. They are all available within the Snorby interface but documented here just in case.

<pre>Snorby::Worker.stop      # Stop The Snorby Worker
Snorby::Worker.start     # Start The Snorby Worker
Snorby::Worker.restart   # Restart The Snorby Worker
Snorby Cache Jobs</pre>

This will manually run the sensor cache job - pass true or false for verbose output
<pre>Snorby::Jobs::SensorCacheJob.new(true).perform</pre>

This will manually run the daily cache job - once again passing true or false for verbose output
<pre>Snorby::Jobs::DailyCacheJob.new(true).perform</pre>

Clear All Snorby Cache - You must pass true to this method call for confirmation.
<pre>Snorby::Jobs.clear_cache</pre>

If the Snorby worker is running this will start the cache jobs and set the run_at time for the current time.
<pre>Snorby::Jobs.run_now!</pre>

[[Back to Snorby E-Book|Snorby E-Book]]