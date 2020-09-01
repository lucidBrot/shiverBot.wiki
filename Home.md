This wiki is just notes for my own usage. Probably not useful to you, since you don't have the database.

## Mysql

```mysql
 use shiverdbone; select NOW(), myindex, email, pass from collectionone order by myindex desc limit 1;
```

```mysql
mysql> show full processlist;
+-------+--------+-----------+-------------+---------+------+-------+-----------------------+
| Id    | User   | Host      | db          | Command | Time | State | Info                  |
+-------+--------+-----------+-------------+---------+------+-------+-----------------------+
| 11894 | shiver | localhost | shiverdbone | Query   |    0 | NULL  | show full processlist |
+-------+--------+-----------+-------------+---------+------+-------+-----------------------+
```

## Parsing
```bash
 python3.6 -c "import parse; parse.launchParseFilesInDir('/mnt/oceanPortal/breachcollections19/unarchived/workingDirForParsing/', 'txt');"
```
```bash
mv `ls -d /mnt/oceanPortal/breachcollections19/unarchived/collection1eucombos/* | head -10` /mnt/oceanPortal/breachcollections19/unarchived/workingDirForParsing/
```