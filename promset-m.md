<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> 

```shell
					MariaDB [promset]> describe promset_m_host;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| ip       | varchar(32)  | NO   |     | NULL    |                |
					| port     | int(11)      | NO   |     | NULL    |                |
					| enable   | tinyint(1)   | NO   |     | NULL    |                |
					| file_id  | int(11)      | NO   |     | NULL    |                |
					| label_id | int(11)      | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+
				
					MariaDB [promset]> describe promset_m_url;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| url      | varchar(256) | NO   |     | NULL    |                |
					| enable   | tinyint(1)   | NO   |     | NULL    |                |
					| file_id  | int(11)      | NO   |     | NULL    |                |
					| label_id | int(11)      | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+
					
					MariaDB [promset]> describe promset_m_rule;
					+-----------------+------------------+------+-----+---------+----------------+
					| Field           | Type             | Null | Key | Default | Extra          |
					+-----------------+------------------+------+-----+---------+----------------+
					| id              | int(11)          | NO   | PRI | NULL    | auto_increment |
					| name            | varchar(128)     | NO   | UNI | NULL    |                |
					| enable          | tinyint(1)       | NO   |     | NULL    |                |
					| file_id         | int(11)          | NO   |     | NULL    |                |
					| label_id        | int(11)          | NO   |     | NULL    |                |
					| clause_id       | lint(11)         | NO   |     | NULL    |                |
					| duration_id     | int(11)          | NO   |     | NULL    |                |
					+-----------------+------------------+------+-----+---------+----------------+


					MariaDB [promset]> describe promset_m_label;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| oid      | varchar(32)  | NO   |     | NULL    |                |
					| hostname | varchar(128) | NO   |     | NULL    |                |
					| ip       | varchar(32)  | NO   |     | NULL    |                |
					| organ    | longtext     | NO   |     | NULL    |                |
					| group    | longtext     | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+

					MariaDB [promset]> describe promset_m_file;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| path     | varchar(128) | NO   |     | NULL    |                |
					| name     | varchar(128) | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+



					MariaDB [promset]> describe promset_m_clause;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| clause   | longtext     | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+

						MariaDB [promset]> describe promset_m_duration;
					+----------+--------------+------+-----+---------+----------------+
					| Field    | Type         | Null | Key | Default | Extra          |
					+----------+--------------+------+-----+---------+----------------+
					| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
					| clause   | varchar(128) | NO   |     | NULL    |                |
					+----------+--------------+------+-----+---------+----------------+
```