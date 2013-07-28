== Deprecated SRFIs ==

Larceny v0.97 supports all final SRFIs except for those listed below.  Some of the unsupported SRFIs may be supported in future versions of Larceny, but are listed below to make the list of unsupported final SRFIs complete.

h3. SRFI 4 (homogenous numeric vector datatypes)

Larceny does not support SRFI 4, mainly because the nonstandard lexical syntax of SRFI 4 never really caught on.  (Of the 10 systems we tried, only Bigloo, Gambit, and Kawa support it.)

h3. SRFI 10 (sharp-comma external form)

Larceny does not support SRFI 10 because the R6RS requires `#,...` to be read as `(unsyntax ...)`.

h3. SRFI 14 (character-set library)

Although Larceny supports SRFI 14, it uses the SRFI 14 reference implementation, which "would have to be altered for larger 16 or 32 bit character types such as Unicode".

h3. SRFI 18 (multithreading support)

Larceny does not currently support SRFI 18, which implicitly assumes the kind of memory model that is implicitly assumed by pthreads, and thus has similar problems.

h3. SRFI 21 (real-time multithreading support)

Larceny does not currently support SRFI 21, which implicitly assumes the kind of memory model that is implicitly assumed by pthreads, and thus has similar problems.

h3. SRFI 22 (running Scheme scripts on Unix)

Larceny no longer supports SRFI 22 because it interferes with the parsing of `#!r6rs` and similar flags.  Use R6RS-style Scheme scripts instead, which are supported by Larceny's `scheme-script`.

h3. SRFI 34 (exception handling for programs)

Larceny does not support SRFI 34, which has been superseded by the R6RS.  Use R6RS-style exception handling instead.

h3. SRFI 35 (conditions)

Larceny does not support SRFI 35, which has been superseded by the R6RS.  Use R6RS-style conditions instead.

h3. SRFI 36 (I/O conditions)

Larceny does not support SRFI 36, which has been superseded by the R6RS.  Use R6RS-style conditions instead.

h3. SRFI 40 (a library of streams)

Larceny does not currently support SRFI 40.  SRFI 40 may be superseded by SRFI 41, which Larceny supports in ERR5RS/R6RS modes.  (FIXME)

h3. SRFI 44 (collections)

Larceny does not support SRFI 44.  This SRFI was controversial from its proposal, partly because it appears to presuppose a companion SRFI that has not been finalized.

h3. SRFI 46 (basic `syntax-rules` extensions)

Larceny does not currently support SRFI 46.  We probably just haven't gotten around to it.  (FIXME)

h3. SRFI 47 (array)

Larceny does not support SRFI 47.  It has been superseded by SRFI 63.

h3. SRFI 49 (indentation-sensitive syntax)

Larceny does not support SRFI 49.

h3. SRFI 55 (`require-extension`)

Larceny does not currently support SRFI 55.  We probably just haven't gotten around to it.  (FIXME)

h3. SRFI 58 (array notation)

Larceny does not support SRFI 58.  Its nonstandard lexical syntax has not caught on.  (Of the 10 systems we tried, only SCM supports it.)

h3. SRFI 60 (integers as bits)

Although Larceny supports SRFI 60, it has been superseded by a similar set of R6RS procedures, which are likely to run faster in Larceny.  Use the procedures that are exported by the `(rnrs arithmetic bitwise)` library instead of SRFI 60.

h3. SRFI 66 (octet vectors)

Although Larceny supports SRFI 66, octet vectors have been superseded by the R6RS.  Use bytevectors instead.

h3. SRFI 69 (basic hash tables)

Although Larceny supports SRFI 69, that SRFI contains several design errors and several inherent inefficiencies.  For applications that require hashtables that are compatible with `eq?` or `eqv?` comparisons, Larceny's R6RS-style hashtables are likely to be orders of magnitude more efficient than SRFI 69 hashtables.  Use R6RS-style hashtables instead.

h3. SRFI 70 (numbers)

Larceny does not support SRFI 70, which has been superseded by the R6RS.  Larceny's semantics for numbers is compatible with both the R5RS and the R6RS, but is not compatible with SRFI 70.

h3. SRFI 71 (extended `let`-syntax for multiple values)

Although Larceny supports SRFI 71, we recommend using (`let-values` and `let*-values`) instead.

h3. SRFI 72 (simple hygienic macros)

Larceny does not support SRFI 72, most of which has been superseded by the ERR5RS/R6RS macro systems.  Use `syntax-rules`, `syntax-case`, or explicit-renaming macros instead.

h3. SRFI 74 (octet-addressed binary blocks)

Although Larceny supports SRFI 74, it has been superseded by the R6RS.  Use bytevectors instead.

h3. SRFI 86 (`mu` and `nu` simulating `values` and `call-with-values`, and their related `let`-syntax)

Although Larceny supports SRFI 86, it is extremely complex, takes a long time to compile, and does not appear to have compelling advantages over the more standard mechanisms it simulates.

h3. SRFI 88 (keyword objects)

Larceny does not support SRFI 88.  Use symbols instead.

h3. SRFI 89 (optional and named parameters)

Larceny does not support SRFI 89, which presupposes the deprecated SRFI 88.

h3. SRFI 90 (extensible hash table constructor)

Larceny does not support SRFI 90, which presupposes the deprecated SRFIs 69, 88, and 89 while adding only one truly useful feature, weak references, which should be the subject of an independent SRFI.  Use R6RS-style hashtables instead.

h3. SRFI 94 (type-restricted numerical functions)

Larceny does not support SRFI 94, parts of which have been superseded by R6RS standard libraries.  Use the R6RS library procedures instead.

h3. SRFI 95 (sorting and merging)

Although Larceny supports SRFI 95, its most important features have been superseded by an R6RS standard library.  Use the R6RS sorting procedures instead.

