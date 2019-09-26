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