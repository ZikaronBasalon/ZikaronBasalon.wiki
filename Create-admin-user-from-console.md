#### New Manager
```
m=Manager.new(temp_email:'email@whatever.com')
m.save!
u=User.last.dup
u.active_this_year=true
u.email='email@whatever.com'
u.full_name='your name'
u.previous_meta_type=nil
u.previous_meta_id=nil
u.admin=true
u.meta=m
u.save!
```

#### Change User Password
```
u=User.where(email:'email@whatever.com').first
u.password='your_new_password'
u.password_confirmation='your_new_password'
u.save!
```
