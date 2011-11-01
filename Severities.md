# describe severities;
<pre>
+--------------+------------------+------+-----+---------+----------------+
| Field        | Type             | Null | Key | Default | Extra          |
+--------------+------------------+------+-----+---------+----------------+
| id           | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| sig_id       | int(11)          | YES  | MUL | NULL    |                |
| events_count | int(11)          | YES  | MUL | 0       |                |
| name         | varchar(50)      | YES  |     | NULL    |                |
| text_color   | varchar(50)      | YES  | MUL | #ffffff |                |
| bg_color     | varchar(50)      | YES  | MUL | #dddddd |                |
+--------------+------------------+------+-----+---------+----------------+
</pre>

[[Back to Database Schema|Database Schema]]

[[Back to Snorby E-Book|Snorby E-Book]]