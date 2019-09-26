## login
```
$ memsource auth login --user-name ${MEMSOURCE_USERNAME} --password "${MEMSOURCE_PASSWORD}"
+---------+--------------------------------------------------+
| Field   | Value                                            |
+---------+--------------------------------------------------+
| user    | {user object}                                    |
| token   | {token}                                          |
| expires | 2019-09-27 00:58:53+00:00                        |
+---------+--------------------------------------------------+

```
## whoami
```
$ memsource auth whoami
+--------------+--------------------------------------------------+
| Field        | Value                                            |
+--------------+--------------------------------------------------+
| user         | {user object}                                    |
| csrf_token   | None                                             |
| organization | {organization object}                            |
| edition      | {'id': None, 'name': 'DEVELOPER', 'title': None} |
| features     | {'reject_jobs': True}                            |
+--------------+--------------------------------------------------+
```
