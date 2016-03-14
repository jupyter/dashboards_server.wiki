The dashboards server uses the [Passport](http://passportjs.org/) middleware to authenticate users.  You can write your own auth module and configure the server to use it. See the sections below for guidance.

**Note:** These instructions assume you are working out of a git clone of the jupyter-incubator/dashboards_server repository for the time being. They'll change if and when we make a [npm release of the server package](https://github.com/jupyter-incubator/dashboards_server/issues/131).

## Example: Local Shared Auth

The dashboard server ships with an `auth-local.js` module that configures shared-username/password authentication. To use it, set the `USERNAME` and `PASSWORD` environment variables when launching the server. Once configured, the server will greet users with a login form.

```bash
USERNAME=demo PASSWORD="s3cr3t!!" node ./bin/www
```

*Note:* You can use the `make dev` target in the local dev environment instead of running node directly if you wish.

## Example: Twitter OAuth

You can use any Passport strategy to authenticate users. Here's how to implement authentication using the `passport-twitter` strategy. 

First, install the npm package:

```bash
npm install passport-twitter --save
```

Next, create a `./app/auth-twitter.js` file with the following contents:

```javascript
/**
 * Passport JS strategy for Twitter OAuth.
 */
var config = require('./config');
var bodyParser = require('body-parser');
var passport = require('passport');
var TwitterStrategy = require('passport-twitter').Strategy;

module.exports = function(app) {
    app.get('/login', passport.authenticate('twitter'));
    app.get('/login/callback',
        passport.authenticate('twitter', {
            failureRedirect: '/login',
            successReturnToOrRedirect: '/'
        })
    );

    return(new TwitterStrategy({
        consumerKey: config.get('TWITTER_CONSUMER_KEY'),
        consumerSecret: config.get('TWITTER_CONSUMER_SECRET'),
        callbackURL: config.get('TWITTER_CALLBACK_URL')
    }, function(token, tokenSecret, profile, done) {
        return done(null, {
            token: token,
            tokenSecret: tokenSecret,
            username: profile.username
        });
    }));
};
```

Now, [create an application in the Twitter Developer's portal](https://apps.twitter.com/). Set the callback URL for your application to wherever you plan to run your server (http://localhost:3000/login/callback if you're running in the local dev environment).

Export these values to your local shell environment:

```bash
export TWITTER_CONSUMER_KEY='your twitter app key'
export TWITTER_CONSUMER_SECRET='your twitter app secret'
export TWITTER_CALLBACK_URL='http://localhost:3000/login/callback'
```

Finally, start the server with the `auth-twitter` strategy configured.

```bash
AUTH_STRATEGY='./app/auth-twitter' node ./bin/www
```

## Example: Box OAuth

The flow for configuring another OAuth provider will be very similar to the Twitter example above. Here's a quick summary for the Box provider.

Install the `passport-box` package:

```bash
npm install passport-box --save
```

Create `./app/auth-box.js`:

```javascript
/**
 * Passport JS strategy for Box OAuth.
 */
var config = require('./config');
var bodyParser = require('body-parser');
var passport = require('passport');
var BoxStrategy = require('passport-box').Strategy;

module.exports = function(app) {
    app.get('/login', passport.authenticate('box'));
    app.get('/login/callback',
        passport.authenticate('box', {
            failureRedirect: '/login',
            successReturnToOrRedirect: '/'
        })
    );

    return(new BoxStrategy({
        clientID: config.get('BOX_CLIENT_ID'),
        clientSecret: config.get('BOX_CLIENT_SECRET'),
        callbackURL: config.get('BOX_CALLBACK_URL')
    }, function(accessToken, refreshToken, profile, done) {
        return done(null, {
            accessToken: accessToken,
            refreshToken: refreshToken,
            username: profile.login
        });
    }));
};
```

Create an app in the [Box developer portal](https://ibm.app.box.com/developers/services) with the callback URL set appropriately.

Export the critical values to the server environment:

```bash
export BOX_CLIENT_ID='your box app client id'
export BOX_CLIENT_SECRET='your box app client secret'
export BOX_CALLBACK_URL='http://127.0.0.1:3000/login/callback'
```

Start the server with the `auth-box` module:

```bash
AUTH_STRATEGY='./app/auth-box' node ./bin/www
```