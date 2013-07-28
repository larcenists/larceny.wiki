== Deprecated Larceny Extensions ==

h3. `list*`

This procedure will be renamed `cons*` for compatibility with the R6RS.

h3. `some?`, `every?`

These procedures will be renamed `exists` and `for-all` for compatibility with the R6RS.

h3. `list-set!`, `remove!`, `remq!`, `remv!`, `remp!`, `revappend!`, `reverse!`, `set-last!`

Side effects on lists are usually a bad idea.

h3. `getprop`, `putprop`, `remprop`

Property lists are nonstandard and obsolete.  Use hashtables (with `symbol-hash`) instead.

h3. `sort`, `sort!`

Because these are nonstandard, the R6RS sorting procedures (`list-sort`, `vector-sort`, `vector-sort!`) should be used instead.

h3. `integer-logX`, `fxlogX`, `fxrsha`, `fxrshl`, `fxlsh`

Although these procedures are perfectly safe, their semantics is slightly more implementation-dependent than their R6RS equivalents, which should be used instead.

h3. hashtables

Although Larceny's hashtables are (for the most part) better than SRFI 69 hashtables, the R6RS hashtables library is better still and should replace Larceny's hashtable procedures.  The following table shows the R6RS equivalent for Larceny's oldstyle hashtables, where `<searcher>` is assumed to be equivalent to `(lambda (x y) (assp <equiv> x y))`.
<pre><code>
Larceny's oldstyle hashtables                   R6RS equivalent
-----------------------------                   ---------------
(make-hashtable)                                (make-eqv-hashtable)
(make-hashtable <hashfun>)                      (make-eqv-hashtable)
(make-hashtable <hashfun> <searcher>)           (make-hashtable <hashfun> <equiv>)
(make-hashtable <hashfun> <searcher> <size>)    (make-hashtable <hashfun> <equiv> <size>)
(hashtable? <ht>)                               (hashtable? <ht>)
(hashtable-size <ht>)                           (hashtable-size <ht>)
(hashtable-fetch <ht> <key> <default>)          (hashtable-ref <ht> <key> <default>)
(hashtable-get <ht> <key>)                      (hashtable-ref <ht> <key> #f)
(hashtable-put! <ht> <key> <value>)             (hashtable-set! <ht> <key> <value>)
(hashtable-remove! <ht> <key>)                  (hashtable-delete! <ht> <key>)
(hashtable-contains? <ht> <key>)                (hashtable-contains? <ht> <key>)
(hashtable-copy <ht>)                           (hashtable-copy <ht> #t)
(hashtable-clear! <ht>)                         (hashtable-clear! <ht>)
(hashtable-for-each <proc> <ht>)                (call-with-values
                                                 (hashtable-entries)
                                                 (lambda (keys values)
                                                   (vector-for-each <proc> keys values)))
(hashtable-map <proc> <ht>)                     (call-with-values
                                                 (hashtable-entries)
                                                 (lambda (keys values)
                                                   (vector->list
                                                    (vector-map <proc> keys values))))
</code></pre>
In Larceny v0.95 only, Larceny's oldstyle `make-hashtable` has been renamed to `make-oldstyle-hashtable`, and the `make-hashtable` procedure delegates to `make-oldstyle-hashtable`.  After v0.95, `make-hashtable` will delegate to `make-r6rs-hashtable`, which is Larceny's name for the R6RS `make-hashtable` procedure.  Later on, `make-oldstyle-hashtable` and `make-r6rs-hashtable` will become deprecated and will eventually disappear, leaving only R6RS-style hashtables.

h3. `with-input-from-port`, `with-output-to-port`, `with-output-from-string`, `with-output-to-string`

These procedures implement a paradigm that breaks down in multithreaded programs.

