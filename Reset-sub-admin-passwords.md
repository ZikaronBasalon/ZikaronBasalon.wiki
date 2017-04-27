## Reset sub-admin passwords

Edit the file `/lib/tasks/hotfixes.rake`.
In the task `sub_admin_password_reset`, change both values from `set_new_pass_here` to whatever new password you want.<br>
When you push the changes, make sure you push to a temporary branch and then delete it so the new password is not saved in the source code or it's histories.

### Remotely
```
heroku --remote heroku run rake hotfixes:sub_admin_password_reset
```

### Locally
```
bundler exec rake hotfixes:sub_admin_password_reset
```