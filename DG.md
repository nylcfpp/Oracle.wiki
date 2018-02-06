```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE USING CURRENT LOGFILE DISCONNECT FROM SESSION; --实时应用
```
# switchover
```sql
select process,pid,status from v$managed_standby;
SELECT SWITCHOVER_STATUS FROM V$DATABASE; --每次操作前要查看状态
primarySQL> ALTER DATABASE COMMIT TO SWITCHOVER TO PHYSICAL STANDBY;
standbySQLSQL> ALTER DATABASE COMMIT TO SWITCHOVER TO PRIMARY WITH SESSION SHUTDOWN;
standbySQLSQL> alter database open;
standbySQLSQL> ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_2=ENABLE;
standbySQLSQL> startup mount;
```
# failover
```sql
SELECT THREAD#, LOW_SEQUENCE#, HIGH_SEQUENCE# FROM V$ARCHIVE_GAP; --GAP

-- 停止Primary的RFS进程，原Primary数据库默认不再是该Data Guard配置的一部分
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE FINISH FORCE;
-- 原来的Standby切换到Primary
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PERFORMANCE;
-- 确认Standby的归档文件是否连接
SELECT THREAD#, LOW_SEQUENCE#, HIGH_SEQUENCE# FROM V$ARCHIVE_GAP;
-- 如果不为空就必须copy过来，然后手动注册
ALTER DATABASE REGISTER PHYSICAL LOGFILE 'filespec1';
ALTER DATABASE COMMIT TO SWITCHOVER TO PRIMARY;
ALTER DATABASE OPEN;
```

***
```sql
SWITCHOVER:

切换顺序：先主库到备库，再从备库到主库
select switchover_status from v172.20.0.139:1521/ORCL.COM;
alter database commit to switchover to physical standby;  --to standby
alter database commit to switchover to physical standby with session shutdown;  --session active
select switchover_status from v172.20.0.139:1521/ORCL.COM;
alter database commit to switchover to primary;  --to primary
alter database commit to switchover to primary with session shutdown;  --not allowed

FAILOVER:
select * from v$archive_gap;
alter database recover managed standby database finish; --备库有standby log
alter database recover managed standby database finish skip standby logfile; --备库没有standby log
alter database commit to switchover to primary;

alter database set standby database to maximize availability; --primary操作，{PROTECTION | AVAILABILITY | PERFORMANCE}
```