== Deprecated R5RS Syntax and Procedures ==

h3. `delay`, `force`

Andre van Tonder has criticized these features and proposed a better alternative in [SRFI 45](http://srfi.schemers.org/srfi-45/).

h3. `char-ci=?`, `char-ci<?`, `char-ci>?`, `char-ci<=?`, `char-ci>=?`

Although case-insensitive comparisions are defined for characters, it usually makes more sense to compare normalized Unicode strings.

h3. `char-upcase`, `char-downcase`

Although Unicode defines locale-independent case conversions for characters, it usually makes more sense to perform case conversions on strings.

h3. `string-downcase!`, `string-upcase!`

These operations don't really make sense for Unicode strings, where character-by-character case conversions are usually the wrong thing.

h3. `with-input-from-file`, `with-output-to-file`

These procedures implement a paradigm that breaks down in multithreaded programs.

h3. `values`, `call-with-values`

Larceny ignores extra return values in all contexts except those created by `call-with-values`, and coerces zero return values to `#!unspecified` in contexts that demand a single return value.  Some implementations of the R5RS support only the minimal semantics mandated by the R5RS, however, so programs that take advantage of Larceny's semantics are non-portable.

