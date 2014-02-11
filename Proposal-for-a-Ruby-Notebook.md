_Disclaimer: First draft, still work in progress_

Mentor: Daniel Mendler (@minad)

Ruby needs a science notebook with integrated plotting. Two examples of such pieces of software are IPython notebook and Mathematica. There already exists a prototypical Ruby kernel for IPython which this project could be based upon.

* Ruby kernel: https://github.com/minad/iruby
* Example Ruby notebook: http://nbviewer.ipython.org/github/minad/iruby/blob/master/IRuby-Example.ipynb

Ruby already has useful plotting tools, including Plotrb (GSoC 2013 by Wan Zuhao) and Rubyvis. Both produce publication-quality graphics. Integration of the graphics in an interactive notebook would be a very powerful tool for researchers. Work on a Ruby notebook might also necessitate development or extension of some plotting software.

* https://github.com/clbustos/rubyvis
* https://github.com/zuhao/plotrb

As a backend for the project we suggest IPython which is currently opening up to support more languages which is already shown by the IRuby or IJulia kernels.  However there is still a lot of improvement also on the IPython backend.

## Goals of the project

* Improve integration with IPython, work with the IPython developers to improve the support for multiple languages
* Extend the Ruby kernel in such a way that different languages can be used in the notebook (Similar to IPython magics). This would open up a whole world of possibilities (Access to computer algebra systems like octave/maxima, statistical language R, ...). This reflects the fact that scientific work usually involves a lot of different tools. We want to take the pragmatic approach and enable the use of existing tools in a Ruby environment.
* Improve the plotting support and integrate nicely with the existing sciruby libraries
* Improve the general user experience and ensure that a bundle of sciruby libraries + IRuby can be easily installed, to get new users quickly started. (Sciruby still has some rough edges here according to @minad).

The technical aspects are probably very interesting and promise fast progress. However very important is also the general user experience and the better integration with existing scientific tools. A functional Ruby notebook with rich features could draw attention to the Sciruby project and also Ruby in general as a powerful language usable in science.

## Architecture

The IPython architecture is a client server architecture where the evaluating kernel is connected to the frontend by the 0MQ protocol. You can read about the protocol here: http://ipython.org/ipython-doc/dev/development/messaging.html. The current IRuby kernel implements this protocol partially.

### Multi language support via a super-kernel

For the multi-language integration it would probably make sense to create a super-kernel which performs dispatching to subkernels where each kernel handles one language. I proposed such a multi-language architecture at https://github.com/ipython/ipython/issues/4386. The IPython kernel implements multi-languages currently by itself (IPython magics), so maybe we could reuse it or use it as subkernel. The IJulia team decided not to support other languages at the current point.

~~~
                                   /---0mq---> IPython kernel
Frontend <---0mq---> Super-Kernel <---0mq----> Ruby kernel
                                   \---0mq---> Maxima kernel, R kernel, ...
~~~

### Variable passing between different kernels

In a multi-kernel architecture we would obviously have the need to pass variables between the different kernels. For that we would probably have to extend the IPython protocol by which the super-kernel talks to the underlying sub-kernels.

## Brainstorming by @minad

Getting Ruby more usable for science is the general goal. I think the best progress can be made by using the existing great tools. We all love and create open source for exactly that reason. I also played a bit with Python <-> Ruby bridges which could integrate the worlds much better. However this might be very much out of the scope of this project. There are also great technical difficulties standing in the way, e.g. the many different Ruby and Python interpreters and their different APIs.