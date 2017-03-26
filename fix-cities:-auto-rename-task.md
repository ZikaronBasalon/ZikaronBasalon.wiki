look at the file: `hotfixes.rake`.<br><br>
In the array, add names of cities to replace.<br><br>
run it:<br><br>
`heroku` is name of remote of heroku. Can be anything.

### Remotely
```
heroku --remote heroku run rake hotfixes:fix_cities
```

### Locally
```
bundler exec rake hotfixes:fix_cities
```