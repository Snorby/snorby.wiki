## describe classifications;
<pre>
+--------------+------------------+------+-----+---------+----------------+
| Field        | Type             | Null | Key | Default | Extra          |
+--------------+------------------+------+-----+---------+----------------+
| id           | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name         | varchar(50)      | YES  |     | NULL    |                |
| description  | text             | YES  |     | NULL    |                |
| hotkey       | int(11)          | YES  | MUL | NULL    |                |
| locked       | tinyint(1)       | YES  | MUL | 0       |                |
| events_count | int(11)          | YES  | MUL | 0       |                |
+--------------+------------------+------+-----+---------+----------------+
</pre>


[[Back to Database Schema|Database Schema]]

[[Back to Snorby E-Book|Snorby E-Book]]