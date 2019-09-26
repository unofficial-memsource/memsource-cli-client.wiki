## auth: not logged
```
$ memsource auth whoami
Memsource API Error
Error: 401
Error description: auth: not logged
Error Reason: 
Response status: 401
```
### Resolution
This is not an error, the problem is that your Memsource token is not set.  
**To set it properly use:**
```
export MEMSOURCE_USERNAME="<username>"
export MEMSOURCE_PASSWORD="<password>"
export MEMSOURCE_TOKEN=$(memsource auth login --user-name ${MEMSOURCE_USERNAME} --password "${MEMSOURCE_PASSWORD}" -c token -f value)
```