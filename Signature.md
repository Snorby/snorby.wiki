# describe signature;
<pre>
+--------------+------------------+------+-----+---------+----------------+
| Field        | Type             | Null | Key | Default | Extra          |
+--------------+------------------+------+-----+---------+----------------+
| sig_id       | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| sig_class_id | int(11)          | YES  | MUL | NULL    |                |
| sig_name     | text             | YES  |     | NULL    |                |
| sig_priority | int(11)          | YES  | MUL | NULL    |                |
| sig_rev      | int(11)          | YES  |     | NULL    |                |
| sig_sid      | int(11)          | YES  |     | NULL    |                |
| sig_gid      | int(11)          | YES  |     | NULL    |                |
| events_count | int(11)          | YES  | MUL | 0       |                |
+--------------+------------------+------+-----+---------+----------------+
</pre>

[[Back to Database Schema|Database Schema]]

[[Back to Snorby E-Book|Snorby E-Book]]