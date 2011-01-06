The Manifesto
====
Ruby has no equivalent to the beautifully constructed numpy, scipy, and matplotlib libraries for Python. We believe that the time for a Ruby science and visualization package has come and gone. Sometimes when a solution of sugar and water becomes super-saturated, from it precipitates a pure, delicious, and diabetes-inducing crystal of sweetness, induced by no more than the tap of a finger. So it is, we believe, with the need for numeric and visualization libraries in Ruby.

We are not [the first](http://codeforpeople.com/ "Ara Howard") with this idea, but we want to bring it to life.

As a further note, we believe that Ruby scripts are no different from the methods used in a mechanical experiment (e.g., the wetlab), and must be published along with any ''published'' derivative experimental results. The license for SciRuby shall likely reflect this, ultimately.

Who We Are
----
We are [Rubyists](http://www.ruby-lang.org/), lovers of [chunky bacon](http://mislav.uniqpath.com/poignant-guide/ "Why's Poignant Guide"), and [scientists](http://en.wikipedia.org/wiki/Science "Wikipedia: Science"). Driven mad by the glee of our [Python-loving colleagues](http://www.scipy.org/ "SciPy"), we came together [humming Les Mis](http://kids.niehs.nih.gov/lyrics/peopsing.htm).

You should join us! [Sign up by filling out this form.](https://spreadsheets.google.com/viewform?formkey=dG80STQzNjBwbHotTjBDUTNIUUVzOWc6MQ)

Currently, we are:

* [John T. Prince](http://www.chem.byu.edu/users/jtprince), Department of Chemistry & Biochemistry, Brigham Young University

* [John O. Woods](http://github.com/mohawkjohn), Marcotte Lab, The University of Texas at Austin

Why Ruby?
----
First and least, Ruby is a language with a sense of humor.

But more importantly, numerical computation and visualization can be done much better in Ruby, for a number of reasons:

1. ''Everything returns a value.'' Ruby's better object model means better of chaining of computation.
1. ''Iterators'' are way better than ''for'' loops.
1. ''Readability.'' Ruby is incredibly readable, which makes it uber-maintainable.
1. ''Metaprogramming.'' Sometimes the simplest solution is to write a [http://github.com/wycats/thor code generator]. Sometimes, [eigenclasses](http://banisterfiend.wordpress.com/2008/10/06/metaprogramming-in-the-ruby-c-api-part-two-dynamic-methods/) are the cleanest.
1. ''Integration into Rails.'' The influence of Rails on Ruby is undeniable. Web-based visualization for scientific projects is the future.
1. ''R is nice but clunky.'' The learning curve is enormous. It does some things very well, and others not very well at all.

Alternatives and Sources of Inspiration
----
* [rsruby](http://github.com/alexgutteridge/rsruby), [rinruby](http://rinruby.ddahl.org/), [simpler](http://github.com/jtprince/simpler): gems which connect Ruby to R
* [flotomatic](http://github.com/xdotcommer/flotomatic): Rails gem for the Flot Javascript library, for web data visualization.
* [Ruby GSL](http://rb-gsl.rubyforge.org/): Ruby interface for the GNU Scientific Library

Directives
====
Most of the tools necessary for SciRuby already exist. [NArray](http://narray.rubyforge.org/) handles numeric computation; [Statsample](http://ruby-statsample.rubyforge.org/) is a statistical library; and [Rubyvis](http://rubyvis.rubyforge.org/) is a Ruby interface for [Protovis](ttp://vis.stanford.edu/protovis/), for visualization.

We hope to tie these tools together -- imagine the One Ring, but made of Ruby rather than gold -- and improve them, by providing code, documentation, and a community.

Prime Directive
----
All published results obtained using our code must include online publication of any and all source code using our libraries. (This refers not to the constituent parts, but to SciRuby as a whole.)

Components
====
Numeric Array and Matrix Library
----
The broad success of Python is due, in large part, to its numerical computing core, [http://numpy.scipy.org/ numpy].  A few examples: [h5py](http://code.google.com/p/h5py/), [pymol](http://www.pymol.org/), [mdanalysis](http://code.google.com/p/mdanalysis/), *etc*.

Goals: Stable, robust, fast, extremely well-documented core numerical library.

NArray is a fantastic library that has served the community for many years, and it meets many of our requirements (below). Its author has stated a desire to include a rewrite in ruby-core, but notes that he is years away from completing the rewrite. We want to offer him support in that endeavor.

