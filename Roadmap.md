**Want to help with something in this roadmap?** Check out the [Issue Tracker](https://github.com/SciRuby/sciruby/issues?sort=created&direction=desc&state=open).

This document outlines major stops on the way to SciRuby 1.0, and who on the [[Roster]] is responsible for them.

Version 1.0.0 will be the first non-beta release, and version 0.1.0 will be the first beta release. Version numbers of format 0.0.x will indicate alpha releases.

## Website (for 0.0.1)
* @audy is putting together gh-pages for <http://www.sciruby.com>, doing design, etc. **Completed.**
* @mohawkjohn is working on a logo and working on copy-editing (also, this roadmap). **Completed.**
* @mohawkjohn has set up a [Twitter account](http://twitter.com/SciRuby) and will be responsible for social media. **Completed.**
* @mohawkjohn is [setting up a Pledgie account](https://github.com/SciRuby/sciruby/issues/3) for accepting donations.

## Generic vector and matrix interface (0.0.1)
Until NArray rewrite is functional, must depend on NArray-0.5 and Ruby/GSL.

* Assume numeric matrices (as needed) that are indexed `[m,n]` (like GSL, but unlike NArray-0.5).
* Document minimum expectations for the following:
 * 1D array
 * 2D array
 * vector
 * matrix
 * data frame
* Lean toward current GSL syntax.

**See [issue tracker](https://github.com/SciRuby/sciruby/issues/4).**

## Rubyvis (0.0.2)
* @clbustos owns this package: <https://github.com/clbustos/rubyvis>
* Quick plotting from the console.
* We may want to switch to d3 from the existing protovis standard. @clbustos is looking into this.

## Distribution (0.0.3)
* @clbustos owns this package: <http://github.com/clbustos/distribution>
* A more-or-less "complete" set of basic distributions are needed.
 * Many of these are [already done](https://github.com/clbustos/distribution/tree/master/lib/distribution).
 * **Implemented:** Normal/Gaussian, Chisquare, Hypergeometric, Logistic, _F_, Exponential, Binomial, Bivariate Normal, Poisson, Student's _t_, Beta, Gamma
 * **Needed:** Multivariate Normal, Log-normal
* Numeric integration is useful for various probability distributions. **Completed.**
 * @clbustos owns this package: <http://github.com/clbustos/integration>

## Statsample (0.0.4)
* @clbustos owns this package: <https://github.com/clbustos/statsample>
* Integration of statsample, integration, minimization, and distribution into sciruby.

## Additional Distributions (0.0.5)
* Lower priority probability distributions: ?

## NArray Rewrite (0.0.6)
* The Prince Lab is responsible for this, and has already done extensive work: <https://github.com/princelab/narray/wiki>
* SciRuby will be built on top of numeric arrays, e.g.:
`array += 3` instead of `array.map! {|v| v+3 }`
* The new data type will be called Numarray.
 * The spec can be found in one of the branches of sciruby.

## First Beta Release Candidate (0.1.0rc1)
* Clear integration of all subprojects
* More here as we get our feet underneath us.

## Requirements for First Production Release Candidate (1.0.0rc1)
* Ability to work with or without GSL and [statistics2](https://github.com/abscondment/statistics2)
* Full compatibility with JRuby and other popular Ruby implementations.
* More here as we get our feet underneath us.