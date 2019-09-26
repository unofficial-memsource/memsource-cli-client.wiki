## analyse create
```
$ memsource analyse create --jobs jCdLg0uumumSnWiu7Ji2o6 TBNQ1Y7IrKgl3OYPuIjkQ1 --use-project-analysis-settings
+----------------+--------------------------------------------------------------------+
| Field          | Value                                                              |
+----------------+--------------------------------------------------------------------+
| analyse        | {'id': '22659484'}                                                 |
| id             | 321206474                                                          |
| created_by     | {owner object}                                                     |
| date_created   | 2019-09-26 02:08:04+00:00                                          |
| action         | PRE_ANALYSE                                                        |
| async_response | None                                                               |
| parent         | None                                                               |
| project        | {'name': 'Testing project 123', 'uid': 'sJIpHtIiE0hgticXnbETq3'}   |
+----------------+--------------------------------------------------------------------+
```
## analyse show
```
$ memsource analyse show --analyse-id 22659484
+----------------------------------------------------------------------------------------------------------------------------------+---------+-----+-------------+-------------+
| jobs                                                                                                                             | netrate | all | source_lang | target_lang |
+----------------------------------------------------------------------------------------------------------------------------------+---------+-----+-------------+-------------+
| [{'uid': 'jCdLg0uumumSnWiu7Ji2o6', 'filename': 'test_file.md'}, {'uid': 'TBNQ1Y7IrKgl3OYPuIjkQ1', 'filename': 'test_file_a.md'}] |     0.0 | 0.0 | en          | ja          |
+----------------------------------------------------------------------------------------------------------------------------------+---------+-----+-------------+-------------+
```
## analyse project list
```
$ memsource analyse project list --project-id sJIpHtIiE0hgticXnbETq3
+----------+-------------+-----------------------------------------------------------------+----------+------------+---------------------------+-------------+-------------+
| id       | name        | jobs                                                            | provider | type       | date_created              | source_lang | target_lang |
+----------+-------------+-----------------------------------------------------------------+----------+------------+---------------------------+-------------+-------------+
| 22659484 | Analysis #1 | [{'uid': 'jCdLg0uumumSnWiu7Ji2o6', 'filename': 'test_file.md'}, | None     | PreAnalyse | 2019-09-26 02:08:04+00:00 | en          | ja          |
|          |             | {'uid': 'TBNQ1Y7IrKgl3OYPuIjkQ1', 'filename':                   |          |            |                           |             |             |
|          |             | 'test_file_a.md'}]                                              |          |            |                           |             |             |
+----------+-------------+-----------------------------------------------------------------+----------+------------+---------------------------+-------------+-------------+
```
## analyse delete
```
$ memsource analyse delete --analyse-id 22659484
```
## analyse analyse language create
```
$ memsource analyse language create --use-project-analysis-settings --jobs GjxhldVxYbFA2JN2MmOtr0 7WDDlxHOFj9R495tNTC7h2
+-----------+------------+-------------+---------------------------+------------------------+-----------------+
| id        | analyse_id | action      | date_created              | project_uid            | project_name    |
+-----------+------------+-------------+---------------------------+------------------------+-----------------+
| 321207291 | 22659561   | PRE_ANALYSE | 2019-09-26 02:18:42+00:00 | XnrRe6wQlPb0j235Y3h016 | Testing project |
| 321207292 | 22659562   | PRE_ANALYSE | 2019-09-26 02:18:42+00:00 | XnrRe6wQlPb0j235Y3h016 | Testing project |
+-----------+------------+-------------+---------------------------+------------------------+-----------------+
```