## template list 
```
$ memsource template list
+--------+--------------+-------------+-----------------+
| id     | target_langs | source_lang | template_name   |
+--------+--------------+-------------+-----------------+
| 159165 | ['ja']       | en          | projectTemplate |
+--------+--------------+-------------+-----------------+
```

## template show
```
$ memsource template show --project-template-id 159165
+-------------------+-------------------------------------------------------------------------------------------------------------+
| Field             | Value                                                                                                       |
+-------------------+-------------------------------------------------------------------------------------------------------------+
| id                | 159165                                                                                                      |
| template_name     | projectTemplate                                                                                             |
| name              | project                                                                                                     |
| source_lang       | en                                                                                                          |
| target_langs      | ['ja']                                                                                                      |
| note              | None                                                                                                        |
| owner             | None                                                                                                        |
| client            | None                                                                                                        |
| domain            | None                                                                                                        |
| sub_domain        | None                                                                                                        |
| created_by        | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email":                         |
|                   | "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"}                |
| date_created      | 2019-09-09 10:57:22+00:00                                                                                   |
| workflow_steps    | []                                                                                                          |
| workflow_settings | []                                                                                                          |
| business_unit     | None                                                                                                        |
| notify_providers  | None                                                                                                        |
| assigned_to       | [None]                                                                                                      |
+-------------------+-------------------------------------------------------------------------------------------------------------+
```