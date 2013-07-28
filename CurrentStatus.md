The former contents of this page have been transferred to the [http://larceny.ccs.neu.edu/doc/ User Manual](http://www.r6rs.org/ratification/results.html]).

Matthew Flatt of PLT Scheme has produced an excellent R6RS test program, which identified about 20 previously unknown bugs in v0.962.  As of v0.97b1 (25 August 2008), Larceny passed about 99.98% of that program's tests (all but two).  By that flawed but fairly objective measure, Larceny v0.97b1 was the second most R6RS-conformant system available (after Ypsilon) during the last third of 2008, even though full R6RS-conformance is not one of our goals.

The tests that Larceny v0.97b1 still fails show that:
 * Larceny does not enforce the `letrec*` restriction.
 * Larceny's `free-identifier=?` procedure may not do the right thing in a certain situation; the test case is so arcane that we are unsure whether this is a bug in the test program or in Larceny.
 * On Windows, Larceny fails several more tests because the `no-truncate` option is not yet implemented for Windows.

We intend to contribute some test programs of our own, including tests for
 * Unicode case conversions, folding and normalization
 * conversions between numbers and strings
 * `get-datum`

