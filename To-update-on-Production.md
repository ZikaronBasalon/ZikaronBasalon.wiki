```
heroku pg:backups:restore 'http://someservername.com/latest_zikaronbasalon.dump' DATABASE_URL
heroku run rake db:migrate
heroku run rake hotfixes:remove_dashes_in_phone_numbers
heroku run rake hotfixes:send_users_to_last_year
heroku run rake hotfixes:add_place_ids_to_cities
heroku run rake hotfixes:clean_duplicate_cities
heroku run rake hotfixes:reset_witnesses 

```