> Note: this is optional. If you don't need 'reset password' feature you can ignore this guide.

Snibox uses [Mailgun](https://www.mailgun.com/) to send emails on production. You need them just for 'reset password' feature.

On Heroku you can install [mailgun:starter](https://elements.heroku.com/addons/mailgun) addon.

Otherwise follow steps below to setup them:
* Create account on [Mailgun](https://www.mailgun.com/) 
* In `.env` file fill `MAILGUN_*` variables with your values
