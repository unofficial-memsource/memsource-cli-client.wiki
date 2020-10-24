## project list
```
$ memsource project list
+------------------------+-------------+----------+---------------------+---------------------------+--------+------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------+--------------+------------+-----------+
| uid                    | internal_id | id       | name                | date_created              | domain | sub_domain | owner                                                                                                                                                                            | source_lang | target_langs | references | user_role |
+------------------------+-------------+----------+---------------------+---------------------------+--------+------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------+--------------+------------+-----------+
| sJIpHtIiE0hgticXnbETq3 |         245 | 14980993 | Testing project 123 | 2019-09-26 01:37:52+00:00 | None   | None       | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} | en          | ['ja']       | []         | ADMIN     |
| tf1McH2dfCiibisrSAsrf0 |         242 | 14964205 | Other               | 2019-09-24 05:39:54+00:00 | None   | None       | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} | en          | ['ja']       | []         | ADMIN     |
| 3Bozqg0bJ0DJN4UZ8yh91p |         241 | 14964139 | Testing project 123 | 2019-09-24 05:23:32+00:00 | None   | None       | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} | en          | ['ja']       | []         | ADMIN     |
| XnrRe6wQlPb0j235Y3h016 |         240 | 14964099 | Testing project     | 2019-09-24 05:11:47+00:00 | None   | None       | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} | en          | ['ja', 'ko'] | []         | ADMIN     |
+------------------------+-------------+----------+---------------------+---------------------------+--------+------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------+--------------+------------+-----------+
```
## project show
```
$ memsource project show --project-id XnrRe6wQlPb0j235Y3h016
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field        | Value                                                                                                                                                                            |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| uid          | XnrRe6wQlPb0j235Y3h016                                                                                                                                                           |
| internal_id  | 240                                                                                                                                                                              |
| id           | 14964099                                                                                                                                                                         |
| name         | Testing project                                                                                                                                                                  |
| date_created | 2019-09-24 05:11:47+00:00                                                                                                                                                        |
| domain       | None                                                                                                                                                                             |
| sub_domain   | None                                                                                                                                                                             |
| owner        | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} |
| source_lang  | en                                                                                                                                                                               |
| target_langs | ['ja', 'ko']                                                                                                                                                                     |
| references   | []                                                                                                                                                                               |
| user_role    | ADMIN                                                                                                                                                                            |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```
## project delete
```
$ memsource project delete --project-id UbQFFyHtzWXXaJmpy1xfN3 
```
## project create
```
$ memsource project create --name "Testing project 123" --target-langs ja ko --source-lang en
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field        | Value                                                                                                                                                                            |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| uid          | pPEEhFf08hQUoW20D1kryb                                                                                                                                                           |
| internal_id  | 246                                                                                                                                                                              |
| id           | 15095986                                                                                                                                                                         |
| name         | Testing project 123                                                                                                                                                              |
| date_created | 2019-10-11 02:48:25+00:00                                                                                                                                                        |
| domain       | None                                                                                                                                                                             |
| sub_domain   | None                                                                                                                                                                             |
| owner        | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} |
| source_lang  | en                                                                                                                                                                               |
| target_langs | ['ja', 'ko']                                                                                                                                                                     |
| references   | []                                                                                                                                                                               |
| user_role    | ADMIN                                                                                                                                                                            |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```
## project create (from template)
```
$ memsource project create --name "Testing project 123" --template-id 159165
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field        | Value                                                                                                                                                                            |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| uid          | 3orXpzS9VfHPdxLFIbxAA1                                                                                                                                                           |
| internal_id  | 247                                                                                                                                                                              |
| id           | 15095988                                                                                                                                                                         |
| name         | Testing project 123                                                                                                                                                              |
| date_created | 2019-10-11 02:48:43+00:00                                                                                                                                                        |
| domain       | None                                                                                                                                                                             |
| sub_domain   | None                                                                                                                                                                             |
| owner        | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} |
| source_lang  | en                                                                                                                                                                               |
| target_langs | ['ja']                                                                                                                                                                           |
| references   | []                                                                                                                                                                               |
| user_role    | None                                                                                                                                                                             |
+--------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```
## project assign providers (from template)
```
$ memsource project assign providers --project-id "3orXpzS9VfHPdxLFIbxAA1" --template-id 159165
```