It's similar to [Ubuntu development guide](https://github.com/snibox/snibox/wiki/Development:-Ubuntu). 

Just a few additions before setup database:
```
cp .env.production.sample .env
```

Generate secret key:
```
rake secret
```

Insert into `.env` generated secret and adjust database credentials from .env file if needed.

Then setup database:
```
./bin/rake db:setup
```

To precompile assets:
```
RAILS_ENV=production ./bin/rake assets:precompile
```

To launch server:
```
RAILS_ENV=production ./bin/rails s
```

And you don't need to launch Webpack dev server.
