## user get
```
$ memsource user get --user-id 380294
+----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field                            | Value                                                                                                                                                                            |
+----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| id                               | 380294                                                                                                                                                                           |
| user_name                        | robincernin                                                                                                                                                                      |
| first_name                       | Robin                                                                                                                                                                            |
| last_name                        | Cernin                                                                                                                                                                           |
| email                            | r9n.developer@gmail.com                                                                                                                                                          |
| date_created                     | 2019-09-08 09:34:15+00:00                                                                                                                                                        |
| date_deleted                     | None                                                                                                                                                                             |
| created_by                       | {"first_name": "Robin", "last_name": "Cernin", "user_name": "robincernin", "email": "r9n.developer@gmail.com", "role": "ADMIN", "id": "380294", "uid": "i0joEXVYjvh6821clw6Qm5"} |
| role                             | ADMIN                                                                                                                                                                            |
| timezone                         | Europe/London                                                                                                                                                                    |
| note                             | None                                                                                                                                                                             |
| may_edit_approved_terms          | False                                                                                                                                                                            |
| may_reject_jobs                  | False                                                                                                                                                                            |
| editor_machine_translate_enabled | True                                                                                                                                                                             |
| receive_newsletter               | True                                                                                                                                                                             |
| may_edit_translation_memory      | False                                                                                                                                                                            |
| source_langs                     | []                                                                                                                                                                               |
| target_langs                     | []                                                                                                                                                                               |
| workflow_steps                   | []                                                                                                                                                                               |
| clients                          | []                                                                                                                                                                               |
| domains                          | []                                                                                                                                                                               |
| sub_domains                      | []                                                                                                                                                                               |
| project_business_units           | []                                                                                                                                                                               |
| organization                     | {"id": "107427"}                                                                                                                                                                 |
| price_list                       | None                                                                                                                                                                             |
| net_rate_scheme                  | None                                                                                                                                                                             |
| active                           | True                                                                                                                                                                             |
+----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```
## user create
```
$ memsource user create --user-name <username> --first-name Test --last-name User --email testuser@example.com --timezone Europe/Prague --role ADMIN --password <password>
```

## user list
```
$ memsource user list --user-name ljanda

```

+-----------+------------+-----------+--------+----------------+--------------+----------------+--------+------+--------------+--------------+---------------+------------+---------------+-------+
| user_name | first_name | last_name | id     | date_created   | date_deleted | email          | active | note | source_langs | target_langs | terminologist | created_by | timezone      | role  |
+-----------+------------+-----------+--------+----------------+--------------+----------------+--------+------+--------------+--------------+---------------+------------+---------------+-------+
| ljanda    | Ludek      | Janda     | 275741 | 2018-06-19     | null         | ljanda@redhat. | True   |      | []           | []           | False         | ljanda     | Europe/Vienna | ADMIN |
|           |            |           |        | 13:21:35+00:00 |              | com            |        |      |              |              |               |            |               |       |
+-----------+------------+-----------+--------+----------------+--------------+----------------+--------+------+--------------+--------------+---------------+------------+---------------+-------+
```
