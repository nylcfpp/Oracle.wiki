```sql
begin
  sys.dbms_scheduler.create_job(job_name            => 'RPT.JOB_PR_REFRESH',
                                job_type            => 'PLSQL_BLOCK',
                                job_action          => 'begin
  pr_refresh;
  end;',
                                start_date          => to_date('20-10-2017 11:15:32', 'dd-mm-yyyy hh24:mi:ss'),
                                repeat_interval     => 'Freq=Minutely;Interval=8',  --每8分钟运行
                                end_date            => to_date(null),
                                job_class           => 'DEFAULT_JOB_CLASS',
                                enabled             => true,
                                auto_drop           => false,
                                comments            => '');
end;
/
```