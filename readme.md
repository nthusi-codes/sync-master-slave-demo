OpenMRS Replication example

## Step 1: Configure MASTER mysql

update mysql config if necessary (./spoke/conf) mounted to  (/etc/mysql/conf.d)

```bash
[mysqld]
server-id = 10001
log_bin = mysql-bin
binlog_do_db = openmrs
```
Setup to sync user to be used by replication
```bash
    DROP USER IF EXISTS 'syncuser'@'%';
    CREATE USER 'syncuser'@'%' IDENTIFIED WITH mysql_native_password BY 'syncpassword';
    GRANT REPLICATION SLAVE ON *.* TO 'syncuser'@'%';

    FLUSH PRIVILEGES;
```

Load replication settings get GTID

```bash
    SHOW MASTER STATUS;
```

Please note the values `File` and `Position` as shown in this example you values might be different

| Attribure     | Value             |
| ------------- | ----------------- |
| File          | mysql-bin.000003  |
| Position      | 1351              |
| Binlog_Do_DB  | openmrs           |


## Step 2: Configure SLAVE

update mysql config (./hub/conf) (/etc/mysql/conf.d)

```bash
[mysqld]
server-id=10002
relay-log=relay-log-bin
```

Setup to sync user to be used by replication
```bash
    DROP USER IF EXISTS 'syncuser'@'%';
    CREATE USER 'syncuser'@'%' IDENTIFIED WITH mysql_native_password BY 'syncpassword';
    GRANT REPLICATION SLAVE ON *.* TO 'syncuser'@'%';

    FLUSH PRIVILEGES;
```

Ensure values for `MASTER_LOG_FILE` and `MASTER_LOG_POS` are set to as per the `File` and `Position` in step 1

```bash
    CHANGE MASTER TO
     MASTER_HOST='spoke-database',
     MASTER_USER='syncuser',
     MASTER_PASSWORD='syncpassword',
     MASTER_AUTO_POSITION=1;
```

Start slave

```bash
    START SLAVE;

```

Verify replication on slave status has no errors

```bash
   SHOW SLAVE STATUS\G

```
