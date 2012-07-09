# PHP on Heroku

This is a how to guide to get Switchboard up and running on Heroku. To clarify up front, Heroku does official not support PHP. PHP still runs fine under the Cedar Stack, with not all Plugins supported.

## Setup a Heroku app
### Login:

```bash
$ heroku login
Enter your Heroku credentials.
Email: xxx@getkeepsafe.com
Password (typing will be hidden): 
Authentication successful.
```

### Create app:

_switchboard_ being out app name in this doc.

```bash
$ heroku apps:create switchboard
Creating switchboard... done, stack is cedar
http://switchboard.herokuapp.com/ | git@heroku.com:switchboard.git
```

It is important that the new application is created on the Cedar Stack. Get your new Heroku application cloned to your local machine

```bash 
git clone git@heroku.com:switchboard.git .
```

### Install PHP environment

Install _winglians_ getting started on Heroku-PHP kit that you can get under

[https://github.com/winglian/Heroku-PHP](https://github.com/winglian/Heroku-PHP)

and copy the ```switchboard/server/php/src``` folder to ```htdocs```

Now you should be ready to push your new PHP app back to Heroku with ```git push origin master```