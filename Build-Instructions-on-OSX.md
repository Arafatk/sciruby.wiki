# Build Instructions on OSX
## A. Install [XCode](http://itunes.apple.com/us/app/xcode/id448457090) or the [OSX GCC Installer](https://github.com/kennethreitz/osx-gcc-installer)

## B. Installed the necessary libraries either via Homebrew or Fink, as you prefer.
## Via Homebrew (Tested on Mac OSX 10.7 "Lion")
### First install all the necessary homebrew formulas
1. Install [Homebrew](http://wiki.github.com/mxcl/homebrew/installation) `/usr/bin/ruby -e "$(curl -fsSL https://raw.github.com/gist/323731)"`
2. Install gtk+ `brew install gtk+`
3. Install gsl `brew install gsl`
4. Install gtksourceview `brew install gtksourceview`
5. Install librsvg `brew install librsvg`
6. Install imagemagick `brew install imagemagick`

### Errors you might run into during the above process
1. If gtk+ fails to install, try to set the LANG environment variable to "en_US.UTF-8" and run it again.
`export LANG="en_US.UTF-8"`
2. If librsvg fails to install, try to set write permission to the following file(path might change based on current version that you're installing)
`chmod +w /usr/local/Cellar/gdk-pixbuf/2.23.5/lib/gdk-pixbuf-2.0/2.10.0/loaders.cache`
3. The gsl (1.14.7) gem can fail to install due to the Homebrew library being on version 1.15. To resolve this, uninstall the library (`brew uninstall gsl`) and edit the formula (`brew edit gsl`) to download version 1.14. The md5 hash will need to be modified to be `e1a600e4fe359692e6f0e28b7e12a96681efbe52` to match the 1.14 download.

## Via Fink (Tested on Mac OS X 10.6 "Snow Leopard")
### First install all the necessary fink packages
1. Install [Fink](http://www.finkproject.org/download/srcdist.php)
     * tested fink-0.31.4
2. Options selected
     * only 64 bit
     * sudo
     * accept changes on groups
3. Install required libraries and software for SciRuby:
     * `sudo fink install gettext gettext-dev librsvg2 gtksourceview2-dev gtksourceview2-shlibs`
     * accept all the proposed list of packages

List of all installed packages for SciRuby https://gist.github.com/1348827

Installation process will require a lot of time, Fink must download, compile and install each package.

## C. Clone the repository on Github and bundle install
1. Clone the [SciRuby repository](https://github.com/SciRuby/sciruby) `git clone https://github.com/SciRuby/sciruby.git`
2. cd into it. `cd sciruby`
3. Install bundler if you already don't have it `gem install bundler`
4. Execute bundle install `bundle install`
5. Execute the rake task `bundle exec rake newb`