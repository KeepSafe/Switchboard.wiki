# PHP on Heroku

This is a how to guide to get Switchboard example app up and running on your own Heroku. To clarify up front, Heroku does official not support PHP. PHP still runs fine under the Cedar Stack, with not all Plugins supported.

The example app is also deployed under http://switchboard.heroku.com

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

_switchboard_ being our app name in this doc.

```bash
$ heroku apps:create --stack cedar switchboard
Creating switchboard... done, stack is cedar
http://switchboard.herokuapp.com/ | git@heroku.com:switchboard.git
```

It is important that the new application is created on the Cedar Stack. Get your new Heroku application cloned to your local machine

```bash 
$ git clone git@heroku.com:switchboard.git
warning: You appear to have cloned an empty repository.
```

### Copy switchboard example code and push:

```bash
$ cp -r switchboard/server/php/example/* .
```

folder your new heroku app folder. 

Now you should be ready to push your new PHP app back to Heroku with 

```bash
$ git add .
$ git commit -m 'added example Switchboard app'
$ # origin is your heroku app origin
$ git push origin master
```