# Deprecated R7RS Syntax and Procedures

The implementors of Larceny wish to support all relevant standards for Scheme.

We will, however, _deprecate_ features whose inclusion within a standard we believe to have been unwise or wrong-headed.


### ```define-record-type```

R7RS-small speaks of the field names as identifiers, which is incompatible with SRFI 9, SRFI 131, and SRFI 99.  This may seem to be a minor editing error in R7RS-small, but Alex Shinn (who chaired WG1) says the change was made deliberately in the incorrect technical belief that the generativity of R7RS record definitions forces field names to be identifiers rather than symbols.  We assume WG2 will correct this mistake in R7RS-large.  In the meantime, Larceny ignores this one-word error in R7RS-large, and will continue to implement R7RS ```define-record-type``` in a way that makes it compatible with SRFI 9, SRFI 131, and SRFI 99.