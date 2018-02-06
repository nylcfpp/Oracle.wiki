```sql
SELECT * from dba_scheduler_jobs;
```

```sql
BEGIN
  SYS.DBMS_SCHEDULER.CREATE_JOB(JOB_NAME        => 'RPT.JOB_PR_REFRESH',
                                JOB_TYPE        => 'PLSQL_BLOCK',
                                JOB_ACTION      => 'begin
  pr_refresh;
  end;',
                                START_DATE      => TO_DATE('20-10-2017 11:15:32',
                                                           'dd-mm-yyyy hh24:mi:ss'),
                                REPEAT_INTERVAL => 'Freq=Minutely;Interval=8', --每8分钟运行
                                END_DATE        => TO_DATE(NULL),
                                JOB_CLASS       => 'DEFAULT_JOB_CLASS',
                                ENABLED         => TRUE,
                                AUTO_DROP       => FALSE,
                                COMMENTS        => '');
END;
/
```