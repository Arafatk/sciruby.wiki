If you want to get involved, please drop by our [mailing list](http://groups.google.com/group/sciruby-dev) or our IRC channel, #sciruby at `chat.freenode.net`. Please note that SciRuby and NMatrix require Ruby 1.9.2 or higher. Individual components may work with Ruby 1.8, but we may not be able to help you if you have trouble.

We're applying as a mentoring organization in [GSoC 2016](https://developers.google.com/open-source/gsoc/)! Please take a look at the [[Google Summer of Code 2016 Ideas]] page if you want to participate.

If you want to know more about why we're developing SciRuby, read the [[The SciRuby Manifesto]]. You can also take a look at who are our main contributors in the [members page](https://github.com/SciRuby?tab=members).

* [[Installation]] - Instructions for Linux and OS X, with fixes for the most common errors.

## Subprojects

SciRuby is an umbrella for various other projects. Most of the work is done in the underlying libraries:

### Number Crunching

#### Linear Algebra
* [NMatrix](https://github.com/sciruby/nmatrix) (for the standard version of Ruby)
* [MDArray](https://github.com/sciruby/mdarray) (for JRuby)

#### Statistics
* [Statsample](https://github.com/sciruby/statsample)
 * [Statsample TimeSeries](https://github.com/sciruby/statsample-timeseries)
 * [Statsample Bivariate Extension](https://github.com/sciruby/statsample-bivariate-extension)
 * [Statsample GLM](https://github.com/sciruby/statsample-glm)
* [Distribution](https://github.com/sciruby/distribution)

#### Data Analysis and Manipulation

* [daru](https://github.com/v0dro/daru)

#### Miscellaneous Numerical Algorithms
* [Minimization](https://github.com/sciruby/minimization)
* [Integration](https://github.com/sciruby/integration)

### Plotting, Visualization, and UI
* [IRuby](https://github.com/sciruby/iruby), based on IPython
 * [sciruby-notebooks](https://github.com/sciruby/sciruby-notebooks)
* [Rubyvis](https://github.com/clbustos/rubyvis)
* [Plotrb](https://github.com/zuhao/plotrb/)
* [Gnuplotrb](https://github.com/sciruby/gnuplotrb/)
* [Nyaplot](https://github.com/domitry/nyaplot)

### Miscellaneous
* Data mining: [Ruby-band](https://github.com/arrigonialberto86/ruby-band)
* Data publishing: [PubliSci](https://github.com/sciruby/publisci)

## Other projects that we should keep an eye on

We have two lists of projects that we should keep an eye on, because they can be ported to Ruby or they already implement some scientific functionality.

* [[Scientific projects in Ruby]] - Library wrappers and others. We should avoid overlapping with them.
* [[External Software]] - Scientific software that can be useful to have in mind.