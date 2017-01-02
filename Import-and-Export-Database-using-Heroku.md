### To Export from Remote
```
heroku pg:backups:capture
heroku pg:backups:download
```

### To Load backup into local
```
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U db_user -d mydb latest.dump
```
See [here](https://devcenter.heroku.com/articles/heroku-postgres-import-export#export) for more