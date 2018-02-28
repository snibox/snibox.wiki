It's similar to [Ubuntu development guide](https://github.com/snibox/snibox/wiki/Development:-Ubuntu). 

Just a few differences:

To precompile assets:
```
RAILS_ENV=production ./bin/rake assets:precompile
```

To launch server:
```
RAILS_ENV=production ./bin/rails s
```

And you don't need to launch Webpack dev server.
