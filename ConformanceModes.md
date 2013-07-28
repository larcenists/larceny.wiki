Larceny is designed to execute in any of these four modes, as selected by command-line arguments:

 R6RS-conforming::
  ideologically pure, politically correct, pedantically fussy, interpreter-only

 R6RS-compatible::
  should run any reasonable R6RS-conforming program that doesn't raise a violation exception

 ERR5RS-conforming::
  a read/eval/print loop that provides interactive access to all features of the R6RS

 R5RS-conforming::
  Larceny's traditional read/eval/print loop with many ERR5RS and R6RS extensions

The ERR5RS-conforming and R6RS-compatible modes were introduced in Larceny v0.95.  The R6RS-conforming mode has not yet been implemented, partly because the severe portability problems that arose naturally (as programmers tried to write R6RS programs that would run in both Larceny and Ikarus) were more urgent than highlighting the dark corners that will lead to portability problems only when other implementations of the R6RS are released.

h1. R6RS-conforming

This ideologically pure, politically correct mode has two purposes:
 * public relations
 * [wiki:SpankyMode portability testing]

Larceny's R6RS-conforming mode will be entered when Larceny is called as follows:
<pre><code>
    larceny -r6rs -slow -pedantic -program filename
</code></pre>
To make it more difficult for users to enter R6RS-conforming mode without understanding the consequences, the `-slow` option cannot be used without the `-pedantic` and `-program` options, and the `-pedantic` option cannot be used without the `-slow` and `-program` options.

Larceny's R6RS-conforming mode will provide an extremely strict test of [wiki:SpankyMode portability].  For example, the R6RS allows a top-level program to specify a set of libraries, but doesn't specifically allow any of those libraries to be non-standard, and does not specify any portable way for a top-level program to name the files or locations in which any non-standard libraries might be found; from which it follows that no conforming and portable R6RS top-level program can use any non-standard libraries.  Larceny's R6RS-conforming mode will enforce this limitation of the R6RS, just as it will enforce many other implicit restrictions, whether intended or not.  Hence the `-pedantic`.

The R6RS-conforming mode will be implemented by a special interpreter combined with special versions of the standard R6RS libraries that provide a more strenuous [wiki:SpankyMode test of portability] than is absolutely required by the R6RS.  Larceny's R6RS-conforming interpreter may turn out to be one of the slowest ever built, but should satisfy users who are more concerned about conformance and portability than performance and practicality.

h1. R6RS-compatible

Larceny's R6RS-compatible mode is an eminently [wiki:DargoMode practical mode] for running just about any R6RS-conforming program.

Larceny's R6RS-compatible mode is entered when Larceny is called in any of the following ways:
<pre><code>
    larceny -r6rs -fast -program filename
    larceny -r6rs -program filename
    larceny -r6rs -fast < filename
    larceny -r6rs < filename
</code></pre>
On Unix systems, Larceny's R6RS-compatible mode can also be entered via the `scheme-script` that Larceny provides for executing [Scheme scripts](http://www.r6rs.org/final/html/r6rs-app/r6rs-app-Z-H-6.html#node_chap_D).

Larceny's R6RS-compatible mode is almost, but not quite, R6RS-conforming.  The main reason it isn't fully R6RS-conformant is that it doesn't always raise a violation exception when the R6RS says it must.  It raises most of those exceptions, however, and provides roughly the same level of memory safety as languages like Java and C#.  Larceny's principal deviations from R6RS-conformance are:

 * Larceny does not conform to known errors in the R6RS.

 * Larceny does not enforce deliberate weaknesses and restrictions whose primary purpose is to justify additional features.

 * Larceny may not support all of the additional features whose primary purpose is to work around the deliberate weaknesses and restrictions of the R6RS.  Such features, whether supported or not, will be classified as [wiki:DeprecatedFeatures deprecated].

 * The R6RS specifies `letrec*` semantics for internal definitions, and also requires a violation exception to be raised if a `letrec` or `letrec*` restriction is violated.  Absent a new flow analysis, enforcement of these new mandates is costly in time and/or space.  R6RS programmers are unlikely to write code that deliberately violates the `letrec` or `letrec*` restriction, and while a combinatorial search for accidental violations is planned for Larceny's R6RS-conforming mode, that search is too expensive for routine use in a practical mode of execution.  We believe most users of Larceny's R6RS-compatible mode would prefer we spend our time on more useful flow analyses than on this ill-considered mandate.  For users who insist upon enforcement, however, a future version of Larceny will supply a compiler option that enforces the restrictions without regard to the consequent degradation of performance.

 * Twobit currently rejects programs that contain apparent errors of certain kinds.  In many programming situations, we believe it is better to reject such programs at compile time than to let them execute, but we also recognize that there are situations in which the compiler should merely warn the programmer without rejecting the program altogether.  We will offer this choice via a compiler switch, but it will take some time for us to modify Twobit so it can generate correct code for all programs, no matter how error-ridden they appear to Twobit.

h1. ERR5RS-conforming

Larceny's [wiki:AerynMode ERR5RS mode] combines Larceny's traditional interactive read/eval/print with the library-centric semantics and features available to R6RS-style batch programs.  Larceny was the first implementation of [ERR5RS](http://scheme-punks.org/wiki/index.php?title=ERR5RS:Charter).

Larceny's ERR5RS-conforming mode is entered when Larceny is called like this:
<pre><code>
    larceny -err5rs
</code></pre>
For more information on Larceny's ERR5RS-conforming mode, please see Larceny's [User Manual](http://larceny.ccs.neu.edu/doc/user-manual.chunked/ar01s03.html#Err5rsSection).

h1. R5RS-conforming

This is Larceny's [wiki:TraditionalMode traditional mode] of execution, which remains the default.  It provides R5RS syntax and semantics (e.g. case-insensitivity as an option) while offering many ERR5RS and R6RS features as extensions or as options that can be selected via parameters and/or dynamic loading (e.g. case-sensitivity required, internal definitions are like `letrec*`, the R6RS io system, all ERR5RS and R6RS data types).

Larceny's R5RS-conforming mode is entered when Larceny is called like this:
<pre><code>
    larceny -foldcase
</code></pre>
Omitting the `-foldcase` option enters Larceny's default mode, which is case-sensitive but otherwise R5RS-conforming.
