Our current implementation of numeric arrays is called [NMatrix](https://github.com/sciruby/nmatrix) and it's also our most active project. Please be aware that most of this document is outdated and refer to NMatrix's repository and documentation.

## Motivation & Background

True numeric arrays allow for:

1. Memory efficiency (densely packed data)
2. Speed (applying numerical operations across the dataset)
3. Concise code for numerical operations 
    * **array += 3**   vs.   **array.map! {|v| v + 3}**

By default, Sciruby code should assume that it is working with numeric arrays.

For maximum portability, Sciruby should operate on plain ruby code.  For maximum efficiency, Sciruby should take advantage of numeric array processing (like NArray or GSL) when available.  To achieve this, we need:

1. A minimal interface for how a numeric array should behave
2. A pure ruby implementation of that interface.
3. Wrapper code so that true numeric arrays (e.g., NArray) fulfill the implementation.

## A default numeric array package - NArray

A default numeric array package will help us achieve a sensible, functional minimal interface.

I propose we use **NArray-0.5 with an eye towards the NArray-rewrite**.  (Primarily, the _eye towards the NArray rewrite_ is that matrix indexing be done (m,n) like numpy and matlab and unlike NArray-0.5)

NArray rewrite (> 0.7) should be the true numeric array foundation for Sciruby.  There is talk that it will be incorporated into ruby core when complete.  The problem remains: the code and the interface for the rewrite is only partially complete.  In the meantime, we should write our own interface and let the rewrite conform to it (whether natively or through a sciruby wrapper).

We've considered using GSL Vectors and Matrices as the backbone, but this has two downsides:

1. GSL only implements the *double* type (no integers)
2. GSL is more difficult than NArray to get working on different platforms.

Also, NArray is a dependency of ruby-GSL, so if you have ruby-GSL, you definitely have NArray.

# Specification

A name for the generic interface??

Ideas: Genarray, Numarray, Narr

Until we have concensus, this document will use **Numarray**

~Clbustos: I prefer something related to Vector, as GSL and R. Ideas: Nvector or Numvector  
~John P: I also like Nvector, but what about reshaping a 1D array into a higher level array?  Because Vector is associated so strongly with 1D, I'm hesitant to use 'vector' or 'matrix'.  Or, perhaps reshaping is not all that useful (I've never used it) so this isn't an issue?  .... hmmm
~Clbustos: But is very common to talk about n-dimensional vector. On R, matrix and higher dimensional vector are stored as vectors; dims attributes set the user interface to data, really.
## 1-D Numarray

### - is Enumerable

This means that you can do things like *numarray.each_cons(3)*.  The downside is that these will all be roughly as slow (and actually slightly slower since objects must be cast into ruby objects in the loop) as if they were done with a normal array.

Warning: **Numarrays are enumerable, but usage of this feature should be used judiciously**

~Clbustos: But we could cache the ruby version of the vector to prevent useless castings. This cache should be accessible to user

### - is composed of one of 3 basic Types (:int32, :float64, :complex128)

Under the hood, native Ruby implements 3 basic types: int32, float64, and complex128 (two float64's)

Based on what is possible with a pure ruby implementation, I suggest these be the *minimal types*:

* int32
* float64
* complex128

numarray.dtype # => :int32, :float64, :complex128


~Clbustos: Don't forget rationals....
*What about booleans?*
~Clbustos: Later...

NOTE: NArray-rewrite has an expanded range of defined types (like Numpy) and other, more complex types can be defined.

### - responds to #dtype

dtype is numpy's way of asking what type of data is being (or can be) stored.

~Clbustos: Should return a symbol, of course :)

### - is cast to highest type with Numarray#[]

    Numarray[1,2,3]  # creates an :int32 Numarray
    Numarray[1,2,3.0] # creates a :float64 Numarray
    Numarray[1,2,Complex(0,2)] # creates a :complex128 Numarray

### - [What rules should govern Numarray#new??]

    Numarray.new(*args) ????????

~Clbustos: For me 
  - An array: send to []
  - A number: create a float64 array with size n

### - responds to #dim, #rank, #shape, #total

    # for a 1D Numarray:
    numarray.dim # => 1  (same as rank)
    numarray.shape # => [1]
    numarray.total # => same as size for 1D array

### - set/get on single Index #[]

    numarray[3]  # => 22
    numarray[3] = 77

### - avoid Slicing??

Slicing is problematic for this reason:

NArray 0.5 creates a copy of the data when a slice is performed (like an Array), but NArray-rewrite creates a shallow copy (like numpy).

    a_slice = numarray[0,10]
    # NArray rewrite (and numpy):
    a_slice[1] = 99  # changes a_slice and numarray because a_slice is a shallow copy
    # NArray 0.5 and Ruby Arrays
    a_slice[1] = 99  # only changes a_slice, numarray is untouched

**How do we generate consistent slicing across a pure ruby implementation, a temporary NArray backend, and NArray-rewrite?**

***Until we solve that issue, slicing should be avoided.***
~Clbustos: Slicing is very important!!!! A shallow copy should be created, until user try to change one of the arrays. Then, we make a copy.
~mattpeterson: I think we'd definitely want to use slices.  Something I find myself doing a lot in Python.
~Clbustos: R uses slicing a lot. Indeed, we should allows thing like a[nil,1..3] or a[[:a,:b],-1], equivalent to R counterparts.
  - nil: elements of a dimension
  - numeric Range: elements from first to end value
  - symbol: if rownames or colnames are set, returns the correct row/column
  - negative Integer: delete the specific element / row / column / n-dimension vector  
### - Does basic arithmetic

    new_numarray = numarray + 5

    # any modifications necessary from NArray 0.5 specification??
    -self
    self + other
    self - other
    self * other
    self / other
    self % other
    self ** other
    self.abs

    self.add! other
    self.sbt! other
    self.mul! other
    self.div! other
    self.mod! other

### - Others???

cum, sum ??? etc.
(#reduce or #inject work, but they rely on slower enumeration)

~mattpeterson: Vector/Array norms?
~Clbustos: What norms?
~mattpeterson:  On second thought, we may want to include these in a separate linear algebra class, and not in the base interface.  I was just going through code I've used recently, and I've used the L2 norm in some scripts I've written recently.

## 2D-Numeric Array

### - indexed (m,n) like numpy and NArray-rewrite

### - #each_element iterates through each element in the array

### - #each_row itearates through each row in the 2D array

### - should #each alias #each_element or #each_row ????

Case for each_element:

* NArray-0.5 behaves this way
* Views a 2D array as a shaped collection of elements
* Most numeric operations tend to act on arrays like this (under the hood they merely walk through each element [in C, of course]).

Case for each_row:

* numpy iterates through rows by default.
* Ruby Arrays iterate through rows by default.
* Views a 2D array as a collection of rows

***Until we resolve #each, I suggest we use #each_element or #each_row explicitly.***

### - other specs???

C API should be very clear. The main problem with Ruby/GSL is that its C interface is not documented outside the code, so creating extensions which interact with Ruby/GSL objects is hard. 