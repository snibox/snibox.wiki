#### Guides for various platforms
* [macOS](https://github.com/snibox/snibox/wiki/Development:-macOS)
* [Ubuntu](https://github.com/snibox/snibox/wiki/Development:-Ubuntu)
* [Vagrant](https://github.com/snibox/snibox/wiki/Development:-Vagrant)

#### Emails
Snibox uses [Mailtrap](https://mailtrap.io/) to send development emails. You need them just for 'reset password' feature.

Follow steps below to setup them:
* Create account on [Mailtrap](https://mailtrap.io/). 
* Copy `.env.development.sample` to `.env.development`: `cp .env.development.sample .env.development`
* In `.env.development` file fill `MAILTRAP_*` variables with your values.