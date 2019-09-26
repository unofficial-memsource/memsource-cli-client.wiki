## project list
```
$ memsource project list -c uid -c id -c name -c domain -c sub_domain -c source_lang -c target_langs -c references
+------------------------+----------+---------------------+--------+------------+-------------+--------------+------------+
| uid                    | id       | name                | domain | sub_domain | source_lang | target_langs | references |
+------------------------+----------+---------------------+--------+------------+-------------+--------------+------------+
| UbQFFyHtzWXXaJmpy1xfN3 | 14964215 | new project         | None   | None       | en          | ['ja', 'ko'] | []         |
| tf1McH2dfCiibisrSAsrf0 | 14964205 | Other               | None   | None       | en          | ['ja']       | []         |
| 3Bozqg0bJ0DJN4UZ8yh91p | 14964139 | Testing project 123 | None   | None       | en          | ['ja']       | []         |
| XnrRe6wQlPb0j235Y3h016 | 14964099 | Testing project     | None   | None       | en          | ['ja', 'ko'] | []         |
+------------------------+----------+---------------------+--------+------------+-------------+--------------+------------+

```
## project show
```
$ memsource project show --project-id UbQFFyHtzWXXaJmpy1xfN3 -c uid -c id -c name -c domain -c sub_domain -c source_lang -c target_langs -c references
+--------------+------------------------+
| Field        | Value                  |
+--------------+------------------------+
| uid          | UbQFFyHtzWXXaJmpy1xfN3 |
| id           | 14964215               |
| name         | new project            |
| domain       | None                   |
| sub_domain   | None                   |
| source_lang  | en                     |
| target_langs | ['ja', 'ko']           |
| references   | []                     |
+--------------+------------------------+
```
## project delete
```
$ memsource project delete --project-id UbQFFyHtzWXXaJmpy1xfN3 
```
## project create
```
$ memsource project create --name "Testing project 123" --target-langs ja ko --source-lang en
+--------------+------------------------------------+
| Field        | Value                              |
+--------------+------------------------------------+ 
| uid          | IW3RC2hw34Hu6hLEdl0ce2             |
| internal_id  | 244                                |
| id           | 14980976                           |
| name         | Testing project 123                |
| date_created | 2019-09-26 01:28:02+00:00          |
| domain       | None                               |
| sub_domain   | None                               |
| owner        | {owner object}                     |
| source_lang  | en                                 |
| target_langs | ['ja', 'ko']                       |
| references   | []                                 |
| user_role    | ADMIN                              |
+--------------+------------------------------------+
```
## project template create
```
$ memsource project template create --name "Testing project 123" --template-id 159165
+--------------+---------------------------------+
| Field        | Value                           |
+--------------+---------------------------------+
| uid          | sJIpHtIiE0hgticXnbETq3          |
| internal_id  | 245                             |
| id           | 14980993                        |
| name         | Testing project 123             |
| date_created | 2019-09-26 01:37:52+00:00       |
| domain       | None                            |
| sub_domain   | None                            |
| owner        | {owner object}                  |
| source_lang  | en                              |
| target_langs | ['ja']                          |
| references   | []                              |
| user_role    | None                            |
+--------------+---------------------------------+
```