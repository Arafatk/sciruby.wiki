Want to help with something in this roadmap? Check out our [issue tracker](https://github.com/SciRuby/sciruby/issues) and our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/sciruby-dev). You can also find us on IRC: #sciruby at `chat.freenode.net`.

This document outlines major stops on the way to SciRuby 1.0.0, and who is responsible for them. Each subproject has (or should have) its own roadmap; links to them are provided here.

Version 1.0.0 will be the first non-beta release, and version 0.1.0 will be the first beta release. Version numbers of format 0.0.x will indicate alpha releases.

### First Beta Release Candidate (0.1.0rc1)
* Clear integration of all subprojects
* More here as we get our feet underneath us.

### Requirements for First Production Release Candidate (1.0.0rc1)
* Ability to work with or without GSL and [statistics2](https://github.com/abscondment/statistics2). Must fix rb-gsl incompatibility with NMatrix asap.
* Compatibility with JRuby as its the most developed Ruby implementation after MRI (and it's multi-threaded).

# Subprojects

### [NMatrix](https://github.com/sciruby/nmatrix) 0.0.4 (@mohawkjohn)
* [NMatrix roadmap](https://github.com/SciRuby/nmatrix/wiki/Roadmap).
* [NMatrix issue tracker](https://github.com/SciRuby/nmatrix/issues/).

### [Rubyvis](https://github.com/clbustos/rubyvis) 0.0.2 (@clbustos)
* There are various pull requests that should be merged!
* Switching to D3 seems like a good move.

### [Distribution](http://github.com/sciruby/distribution) 0.0.3 (@clbustos)
* A more-or-less "complete" set of basic distributions are needed.
 * Many of these are [already done](https://github.com/clbustos/distribution/tree/master/lib/distribution).
 * **Implemented:** Normal/Gaussian, Chisquare, Hypergeometric, Logistic, _F_, Exponential, Binomial, Bivariate Normal, Poisson, Student's _t_, Beta, Gamma
 * **Needed:** Multivariate Normal, Log-normal

### [Statsample](http://github.com/sciruby/statsample) 0.0.4 (@clbustos)
* Integration of statsample, integration, minimization, and distribution into sciruby.