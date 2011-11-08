## Via Homebrew
(Tested on Mac OSX Lion)
### First install all the necessary homebrew formulas
1. Install [Homebrew](http://wiki.github.com/mxcl/homebrew/installation) `/usr/bin/ruby -e "$(curl -fsSL https://raw.github.com/gist/323731)"`
2. Install gtk+ `brew install gtk+`
3. Install gsl `brew install gsl`
4. Install gtksourceview `brew install gtksourceview`
5. Install librsvg `brew install librsvg`

### Errors you might run into during the above process
1. If gtk+ fails to install, try to set the LANG environment variable to "en_US.UTF-8" and run it again. `export LANG="en_US.UTF-8"`
2. If librsvg fails to install, try to set write permission to the following file(path might change based on current version that you're installing)
`chmod +w /usr/local/Cellar/gdk-pixbuf/2.23.5/lib/gdk-pixbuf-2.0/2.10.0/loaders.cache`

### Clone the repository on Github and bundle install
1. Clone the [SciRuby repository](https://github.com/SciRuby/sciruby) `git clone https://github.com/SciRuby/sciruby.git`
2. cd into it. `cd sciruby`
3. Install bundler if you already don't have it `gem install bundler`
4. Execute bundle install `bundle install`
5. Execute the rake task `bundle exec rake newb`
