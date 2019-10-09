## job create
```
$ memsource job create --filenames test_file.md test_file_a.md --target-langs ja --project-id sJIpHtIiE0hgticXnbETq3
+------------------------+--------+--------------------------+----------------+--------------+
| id                     | status | date_created             | filename       | target_langs |
+------------------------+--------+--------------------------+----------------+--------------+
| jCdLg0uumumSnWiu7Ji2o6 | NEW    | 2019-09-26T01:53:47+0000 | test_file.md   | ja           |
| TBNQ1Y7IrKgl3OYPuIjkQ1 | NEW    | 2019-09-26T01:53:49+0000 | test_file_a.md | ja           |
+------------------------+--------+--------------------------+----------------+--------------+
```
## job list
```
$ memsource job list --project-id tf1McH2dfCiibisrSAsrf0
+------------------------+--------+-----------+-------------+---------------+----------+----------+---------------------------+----------+------------+
| uid                    | status | providers | target_lang | workflow_step | filename | date_due | date_created              | imported | continuous |
+------------------------+--------+-----------+-------------+---------------+----------+----------+---------------------------+----------+------------+
| HqyKZeLZRupR4dSD9MQtR3 | NEW    | []        | ja          | None          | filea.md | None     | 2019-09-24 05:44:22+00:00 | True     | False      |
| 6N1yQ3cMBEippyPoyD6yx0 | NEW    | []        | ja          | None          | fileb.md | None     | 2019-09-24 05:44:24+00:00 | True     | False      |
+------------------------+--------+-----------+-------------+---------------+----------+----------+---------------------------+----------+------------+
```
## job delete
```
$ memsource job delete  --project-id tf1McH2dfCiibisrSAsrf0 HqyKZeLZRupR4dSD9MQtR3 6N1yQ3cMBEippyPoyD6yx0
Accepted request to delete jobs: ['HqyKZeLZRupR4dSD9MQtR3', '6N1yQ3cMBEippyPoyD6yx0'] in project tf1McH2dfCiibisrSAsrf0
```
## job show
```
$ memsource job show --project-id sJIpHtIiE0hgticXnbETq3 --job-id jCdLg0uumumSnWiu7Ji2o6
+-------------------------+------------------------------------------------------------------+
| Field                   | Value                                                            |
+-------------------------+------------------------------------------------------------------+
| uid                     | jCdLg0uumumSnWiu7Ji2o6                                           |
| status                  | NEW                                                              |
| providers               | []                                                               |
| source_lang             | en                                                               |
| target_lang             | ja                                                               |
| workflow_level          | 1                                                                |
| workflow_step           | None                                                             |
| filename                | test_file.md                                                     |
| date_due                | None                                                             |
| words_count             | 1                                                                |
| begin_index             | 0                                                                |
| end_index               | 0                                                                |
| is_parent_job_split     | False                                                            |
| date_created            | 2019-09-26 01:53:47+00:00                                        |
| project                 | {'name': 'Testing project 123', 'uid': 'sJIpHtIiE0hgticXnbETq3'} |
| last_workflow_level     | 1                                                                |
| work_unit               | None                                                             |
| imported                | True                                                             |
| continuous              | False                                                            |
| continuous_job_info     | None                                                             |
| original_file_directory |                                                                  |
+-------------------------+------------------------------------------------------------------+
```
## job file download (bilingual MXLF)
```
$ memsource job file download --type bilingual --project-id XnrRe6wQlPb0j235Y3h016 --job-id 7WDDlxHOFj9R495tNTC7h2 
+--------+-------------------------------+
| Field  | Value                         |
+--------+-------------------------------+
| type   | bilingual                     |
| format | MXLF                          |
| path   | /tmp/test_file-en-ja-T.mxliff |
+--------+-------------------------------+
```
## job file download (bilingual XLIFF)
```
$ memsource job file download --type bilingual --project-id XnrRe6wQlPb0j235Y3h016 --job-id 7WDDlxHOFj9R495tNTC7h2  --bilingual-format XLIFF
+--------+----------------------------+
| Field  | Value                      |
+--------+----------------------------+
| type   | bilingual                  |
| format | XLIFF                      |
| path   | /tmp/test_file-en-ja-T.xlf |
+--------+----------------------------+
```
## job file download (bilingual DOCX)
```
$ memsource job file download --type bilingual --project-id XnrRe6wQlPb0j235Y3h016 --job-id 7WDDlxHOFj9R495tNTC7h2  --bilingual-format DOCX
+--------+-----------------------------+
| Field  | Value                       |
+--------+-----------------------------+
| type   | bilingual                   |
| format | DOCX                        |
| path   | /tmp/test_file-en-ja-T.docx |
+--------+-----------------------------+
```
## job file download (target)
```
$ memsource job file download --type target --project-id XnrRe6wQlPb0j235Y3h016 --job-id 7WDDlxHOFj9R495tNTC7h2  --target-format ORIGINAL
+--------+---------------------------+
| Field  | Value                     |
+--------+---------------------------+
| type   | target                    |
| format | ORIGINAL                  |
| path   | /tmp/test_file-en-ja-C.md |
+--------+---------------------------+
```
## job file download (original)
```
$ memsource job file download --type original --project-id XnrRe6wQlPb0j235Y3h016 --job-id 7WDDlxHOFj9R495tNTC7h2  
+-------+-------------------+
| Field | Value             |
+-------+-------------------+
| type  | original          |
| path  | /tmp/test_file.md |
+-------+-------------------+
```