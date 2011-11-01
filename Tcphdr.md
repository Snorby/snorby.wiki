# describe tcphdr;
<pre>
+-----------+---------+------+-----+---------+-------+
| Field     | Type    | Null | Key | Default | Extra |
+-----------+---------+------+-----+---------+-------+
| sid       | int(11) | NO   | PRI | NULL    |       |
| cid       | int(11) | NO   | PRI | NULL    |       |
| tcp_sport | int(11) | YES  | MUL | NULL    |       |
| tcp_dport | int(11) | YES  | MUL | NULL    |       |
| tcp_seq   | int(11) | YES  |     | NULL    |       |
| tcp_ack   | int(11) | YES  |     | NULL    |       |
| tcp_off   | int(11) | YES  |     | NULL    |       |
| tcp_res   | int(11) | YES  |     | NULL    |       |
| tcp_flags | int(11) | YES  |     | NULL    |       |
| tcp_win   | int(11) | YES  |     | NULL    |       |
| tcp_csum  | int(11) | YES  |     | NULL    |       |
| tcp_urp   | int(11) | YES  |     | NULL    |       |
+-----------+---------+------+-----+---------+-------+
</pre>

[[Back to Database Schema|Database Schema]]

[[Back to Snorby E-Book|Snorby E-Book]]