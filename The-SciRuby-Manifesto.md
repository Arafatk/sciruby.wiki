The Manifesto
====
Ruby has no equivalent to the beautifully constructed numpy, scipy, and matplotlib libraries for Python. We believe that the time for a Ruby science and visualization package has come and gone. Sometimes when a solution of sugar and water becomes super-saturated, from it precipitates a pure, delicious, and diabetes-inducing crystal of sweetness, induced by no more than the tap of a finger. So it is, we believe, with the need for numeric and visualization libraries in Ruby.

We are not [the first](http://codeforpeople.com/ "Ara Howard") with this idea, but we want to bring it to life.

Who We Are
----
We are [Rubyists](http://www.ruby-lang.org/), lovers of [chunky bacon](http://mislav.uniqpath.com/poignant-guide/ "Why's Poignant Guide"), and [scientists](http://en.wikipedia.org/wiki/Science "Wikipedia: Science"). Driven mad by the glee of our [Python-loving colleagues](http://www.scipy.org/ "SciPy"), we came together [humming Les Mis](http://kids.niehs.nih.gov/lyrics/peopsing.htm).

You should join us! [Sign up by filling out this form.](https://spreadsheets.google.com/viewform?formkey=dG80STQzNjBwbHotTjBDUTNIUUVzOWc6MQ)

Currently, we are:

* [John T. Prince](http://www.chem.byu.edu/users/jtprince), Department of Chemistry & Biochemistry, Brigham Young University
* [John O. Woods](http://github.com/mohawkjohn), Marcotte Lab, The University of Texas at Austin
* [Claudio Bustos](http://github.com/clbustos), SEPADE R&D Chief, Chile.

Why Ruby?
----
First and least, Ruby is a language with a sense of humor.

But more importantly, numerical computation and visualization can be done much better in Ruby, for a number of reasons:

1. ''Everything returns a value.'' Ruby's better object model means better chaining of computation.
1. ''Iterators'' are way better than ''for'' loops (each_slice, each_cons, etc.).
1. ''Readability.'' Ruby is incredibly readable, which makes it uber-maintainable.
1. ''Metaprogramming.'' Sometimes the simplest solution is to write a [http://github.com/wycats/thor code generator]. Sometimes, [eigenclasses](http://banisterfiend.wordpress.com/2008/10/06/metaprogramming-in-the-ruby-c-api-part-two-dynamic-methods/) are the cleanest.
1. ''Integration into Rails.'' The influence of Rails on Ruby is undeniable. Web-based visualization for scientific projects is the future.
1. ''R is nice but clunky.'' The learning curve is enormous. It does some things very well, and others not very well at all (try doing a multi-line plot in R).

Alternatives and Sources of Inspiration
----
* [rsruby](http://github.com/alexgutteridge/rsruby), [rserve](https://github.com/clbustos/Rserve-Ruby-client): gems which connect Ruby to R
* [flotomatic](http://github.com/xdotcommer/flotomatic): Rails gem for the Flot Javascript library, for web data visualization.
* [Ruby GSL](http://rb-gsl.rubyforge.org/): Ruby interface for the GNU Scientific Library

Components
====

Please read about our subprojects in [[Home]].
