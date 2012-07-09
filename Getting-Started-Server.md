# PHP on Heroku

This is a how to guide to get Switchboard up and running on Heroku. To clarify up front, Heroku does official not support PHP. PHP still runs fine under the Cedar Stack, with not all Plugins supported.

## Setup a Heroku app
**Login:**

```bash
$ heroku login
Enter your Heroku credentials.
Email: xxx@getkeepsafe.com
Password (typing will be hidden): 
Authentication successful.
```

**Create app:**

```switchboard``` being out app name in this doc.

```bash
$ heroku apps:create switchboard
Creating switchboard... done, stack is cedar
http://switchboard.herokuapp.com/ | git@heroku.com:switchboard.git
```

git clone git@heroku.com:switchboard.git .

Use a starter kit to run PHP on Heroku
https://github.com/winglian/Heroku-PHP
TODO: Install under Apache web server.
Heroku is easy.