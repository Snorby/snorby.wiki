Go to your snorby directory and drop into the rails console:

<pre>rails c</pre>

Then run:

<pre>ReportMailer.daily_report.deliver, ReportMailer.weekly_report.deliver, ReportMailer.monthly_report.deliver</pre>

[[Back to Snorby E-Book|Snorby E-Book]]