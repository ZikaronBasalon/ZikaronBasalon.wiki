### To Export from Remote (Note: This ensures the backup will be of latest version when downloading it)
```
heroku pg:backups:capture
heroku pg:backups:download
```

### Create Backup from Heroku 
* Install Axel `sudo apt-get install axel`
```
axel -n 9 -o latest_zikaronbasalonstaging.dump -N -va `heroku pg:backups:public-url --app zikaronbasalonstaging`
axel -n 9 -o latest_zikaronbasalon.dump -N -va `heroku pg:backups:public-url --app zikaronbasalon`
```
### Restore backup file to Local
* Remember to take `zb_development_dev` from the `database.yml` file
* `--clean` erases the local, first
```
pg_restore --verbose --jobs=8 --clean --no-acl --no-owner  -U postgres -d zb_development_dev latest_zikaronbasalon.dump -h localhost
```
* Make sure to run `bundler exec rake db:migrate` after
* To finish up, run hotfixes:
```
bundler exec rake hotfixes:remove_dashes_in_phone_numbers
bundler exec rake hotfixes:add_place_ids_to_cities
bundler exec rake hotfixes:clean_duplicate_cities
```
 
### copy database from prod to staging
```
heroku pg:backups:restore `heroku pg:backups:public-url -r prod` DATABASE_URL -r staging
```

See [here](https://devcenter.heroku.com/articles/heroku-postgres-import-export#export) for more