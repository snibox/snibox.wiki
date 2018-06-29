#### Guides for various platforms
* [Docker](https://github.com/snibox/snibox/wiki/Deployment:-Docker)
* [Heroku](https://github.com/snibox/snibox/wiki/Deployment:-Heroku)
* [Ubuntu](https://github.com/snibox/snibox/wiki/Deployment:-Ubuntu)

#### Emails
Snibox uses [Mailgun](https://www.mailgun.com/) to send emails on production. You need them just for 'reset password' feature.

On Heroku you can install [mailgun:starter](https://elements.heroku.com/addons/mailgun) addon.

Otherwise follow steps below to setup them:
* Create account on [Mailgun](https://www.mailgun.com/)
* Fill `.env` file with `MAILGUN_*` variables from your account