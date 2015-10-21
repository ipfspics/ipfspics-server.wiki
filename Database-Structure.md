
***
File hash database :

+------------+-------------+------+-----+---------+-------+

| Field      | Type        | Null | Key | Default | Extra |

+------------+-------------+------+-----+---------+-------+

| hash       | varchar(46) | YES  |     | NULL    |       |

| type       | varchar(5)  | YES  |     | NULL    |       |
| nsfw       | tinyint(1)  | YES  |     | 0       |       |
| sfw        | tinyint(1)  | NO   |     | NULL    |       |
| backed_up  | smallint(6) | NO   |     | 0       |       |
| banned     | tinyint(1)  | YES  |     | 0       |       |
| first_seen | int(11)     | YES  |     | NULL    |       |
+------------+-------------+------+-----+---------+-------+

Votes/reports database
+-----------+-------------+------+-----+---------+-------+
| Field     | Type        | Null | Key | Default | Extra |
+-----------+-------------+------+-----+---------+-------+
| hash      | varchar(46) | YES  |     | NULL    |       |
| vote_type | tinytext    | NO   |     | NULL    |       |
| ip        | varchar(45) | NO   |     | NULL    |       |
| timestamp | int(64)     | NO   |     | NULL    |       |
+-----------+-------------+------+-----+---------+-------+

***
