Use Case 1
----------

## Correlation of sets of random numbers

1. Generate two sets of 1000 random numbers each, uniformly distributed between 0.0 and 1.0.  
2. Get Pearson's correlation (r), r^2, slope, and the y-intercept.  
3. Plot an x-y scatterplot and include the regression line.  Include r^2 and the line equation (slope & y-intercept) somewhere on the plot.

### R

```
  # modified from: http://sudoit.blogspot.com/2010/08/regression-line-r2-pearsons-correlation.html
  x = runif(1000, 0.0, 1.0)  # random uniform distribution
  y = runif(1000, 0.0, 1.0)
  pearsons_r = cor(x,y)
  r_squared = pearsons_r^2
  fit = lm(y~x)    # notice the order of variables
  y_intercept = as.numeric(fit$coeff[1])
  slope = as.numeric(fit$coeff[2])
  plot(x,y)
  abline(lm(y~x)) # again, notice the order
  function_string = paste("f(x) = ", slope, "x + ", y_intercept,  sep="")
  r_sq_string = paste("r^2 =", r_squared)
  display_string = paste(function_string, r_sq_string, sep="\n")
  mtext(display_string, side=3, adj=1)  # top right outside of the margin
```

### sciruby (take 1)

_Other thoughts on how this should/could look are most welcome.  This is just imagine-ware right now_

```ruby
  require 'sciruby'  # which requires at least 'sciruby/narray'?? and 'sciruby/stats'??
  (x,y) = 2.times.map { NArray.float(1000).random!(1.0) }  # how would this look in NArray v0.7? What about with GSL backend?
  # how does Statsample do this?
  pearsons_r = Stats.pearsons_r(x,y)  # should this be combined with following line into one call?
  slope, intercept = Stats.slope_intercept(x,y)
  # fill in with rubyvis-like plotting???
  ... lots of nifty plotting and labeling here ...
```
### statsample
```ruby
   require 'statsample'
   include Statsample::Shorthand
   a=Statsample.new_scale(1000) {rand}
   b=Statsample.new_scale(1000) {rand}
   r=Statsample::Bivariate.Pearson.new(a,b)
   puts r.summary # Retrieves r, t and p
   sr=Statsample::Regression::Simple.new_from_vectors(a,b)
   puts "r:#{sr.r}, r^2:#{sr.r2}, a:#{sr.a}, b:#{sr.b}" # I have to implement summary on simple regression
   scatterplot(a,b,:show_regression=>true, :label=>"r^2:#{sr.r2}\nslope=#{sr.a}+#{sr.b}b") # :show_regression and label not implemented yet
```
  

### sciruby (take 2)

```ruby
  # other thoughts?
```
