1. Install brew package manager [https://brew.sh/](https://brew.sh/).

2. Install needed packages: 
```
brew install rbenv ruby-build postgresql yarn
```

3. Install ruby 2.5.1:
```
rbenv install 2.5.1
```

4. Clone the repository:
```
git clone https://github.com/snibox/snibox.git
```

5. Go to project root directory:
```
cd <path_to_project>
```

6. Set ruby local version to 2.5.1 if you have other global version:
```
rbenv local 2.5.1
```
or if you want 2.5.1 to be global:
```
rbenv global 2.5.1
```

7. Install bundler:
```
gem install bundler
```

8. Install dependencies:
```
bundle install
```

9. Install node packages:
```
yarn install --pure-lockfile
```

10. Compile frontend packs:
```
./bin/webpack
```

11. Setup database: 
``` 
./bin/rake db:setup
```

12. Launch development server:
```
./bin/rails s
```

To launch webpack-dev-sever:
```
./bin/webpack-dev-server
```

Visit http://localhost:3000/ to view the project!