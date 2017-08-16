Larceny's usual R7RS mode preserves backward compatibility and interoperability with R6RS code.  Some syntaxes and procedures may use R6RS semantics in addition to or instead of R7RS semantics, and R6RS lexical syntax is allowed in addition to R7RS syntax.

Larceny's `-r7strict` mode improves R7RS conformance at the expense of backward compatibility and interoperability.  In Larceny v1.3, the differences between `-r7strict` and `-r7` are:

* In an R7RS program, all imports must come before all expressions and definitions, just as in R6RS programs.  This is enforced in `-r7strict` mode but not in `-r7` mode.

* R7RS section 4.3.2 can be read as allowing an explicit ellipsis in `syntax-rules` to be one of the literals declared by that same `syntax-rules`, so that is allowed in `-r7strict` mode but treated as an error in `-r7` mode.

* The R6RS standard requires `let-syntax` and `letrec-syntax` to splice their macro-expanded bodies into their context instead of introducing a new contour. That R6RS behavior is not explicitly forbidden by the R7RS, but archives of the working group that developed the R7RS standard record a deliberate decision to break backward compatibility with R6RS by requiring `let-syntax` and `letrec-syntax` to introduce a new contour. Although the R7RS (small) standard fails to mention this significant change in semantics, that must have been an oversight. Larceny's `-r7strict` mode uses the non-splicing semantics, while `-r7` uses the splicing semantics.

* R6RS lexical syntax is disabled in `-r7strict` mode but allowed in `-r7` mode.

----

In Larceny v1.3, the `integer?`, `rational?`, and `real?` procedures exported by `(scheme base)` have R6RS semantics. It is not clear whether that is fully compatible with the R7RS (small) standard, because the R7RS specification of those procedures contradicts itself by saying "`(real? z)` is true if and only if `(zero? (imag-part z))` is true" while giving the following two examples drawn from the R6RS standard, where they serve to emphasize that "`(real? z)` is true if and only if `(zero? (imag-part z))` and `(exact? (imag-part z))` are both true."

```
(real? -2.5+0i)    ==>  #t
(real? -2.5+0.0i)  ==>  #f
```

That has implications for `integer?` and `rational?` because integers must be rational and rationals must be real.

The R7RS contains a "not authoritative" and "possibly incomplete" list of incompatibilities with R6RS that says the R6RS procedures `real-valued?`, `rational-valued?`, and `integer-valued?` were not adopted.  That list of incompatibilities says nothing about any changes to the semantics of `real?`, `rational?`, or `integer?`.  The fact that three related procedures were mentioned but `real?`, `rational?`, and `integer?` were not can be interpreted as evidence suggesting the omission of `real?`, `rational?`, and `integer?` from the list of incompatibilities was less likely to be an oversight than the omission of "and `(exact? (imag-part z))`" from the R7RS specification of the `real?` procedure.

On the other hand, it is possible to argue that both the examples and the list of incompatibilities are "not authoritative" and that the omission of "and `(exact? (imag-part z))`" should be taken as deliberate.  Several members of WG1 have said they do not recall any discussion of this, and there was certainly no discussion when the R7RS was ratified, but at least one R7RS editor believes WG1 deliberately broke backward compatibility and interoperability with R6RS by changing the semantics of the `real?` procedure.

No one has yet come up with a real-world example of portable R7RS code that fails to work with the R6RS semantics.  At least three of Larceny's compiler tables use the R6RS semantics to improve the performance of flonum and compnum arithmetic, so there is a real-world argument for the R6RS semantics and no real-world argument against.

There is, however, a pedantic language-lawyer argument that says the R7RS was intended to be incompatible with the R6RS on this matter.  At least one R7RS editor has been making that argument.

Is there any way to remove this alleged incompatibility by arranging for `-r7strict` mode to be compatible with both the R6RS semantics of `real?` and the seemingly incompatible pedantic interpretation of the R7RS?

----

One approach is to give up on backward compatibility and interoperability by having `-r7strict` mode use a different version of `(scheme base)` in which `real?` has the pedantic semantics instead of the R6RS semantics.  That would utterly destroy interoperability because Larceny's library manager does not allow more than one version of a library to be loaded.  It would not be possible to use a library that imports the pedantic version of `(scheme base)` in the same program with a library that imports the backward-compatible version of `(scheme base)`.

Maintaining a completely separate set of compiled libraries for `-r7` and `-r7strict` would create many new opportunities for confusion and bugs, so we need to find a solution in which those two modes use the same version of `(scheme base)`.

We'd like to find a solution in which all differences between `-r7` and `-r7strict` are controlled by a run-time switch, as in Larceny 1.3.  That would allow both modes to use the same compiled libraries.

The behavior of `real?` could be made sensitive to the mode using a run-time switch.  That would be a practical solution for interpreters, but it is not feasible for optimizing compilers that rely on properties of `real?` at compile time.

To implement the pedantic interpretation of R7RS without breaking backward compatibility and interoperability, we need a solution in which `(zero? (imag-part (make-rectangular x1 0.0)))` is false.

The R7RS specification of `make-rectangular` implies `(imag-part (make-rectangular x1 0.0))` is 0.0, so we need a solution in which `(zero? 0.0)` is false.

That appears to be compatible with the R7RS.  The R7RS does not require `(= 0 0.0)` to be true any more than it requires `(= #e1e23 1e23)` to be true.

The R7RS does require `(= +0.0 -0.0)` to be true.  The R7RS does not require `(eqv? +0.0 -0.0)` to be true.

The best solution we have been able to come up with achieves binary compatibility between the modes by using IEEE arithmetic in the usual R7RS mode but a variation of IEEE arithmetic in `-r7strict` mode.  In `-r7strict` mode, the binary representations of +0.0 and -0.0 are re-interpreted as a very small but positive inexact number.  This can be done by examining the run-time mode switch only in mixed-mode arithmetic comparisons, conversions from inexact to exact, conversions between inexact numbers and strings, and in the `ceiling` and `integer?` procedures:

* `(exact +0.0)` and `(exact -0.0)` return #e1e-999
* IEEE arithmetic operations deliver results consistent with that re-interpretation
* IEEE floating-point comparisons deliver results consistent with that re-interpretation, except
  * `(zero? +0.0)` and `(zero? -0.0)` will need to return false
  * `(positive? +0.0)` and `(positive? -0.0)` will need to return true
  * `(integer? +0.0)` and `(integer? -0.0)` will need to return false
  * `(ceiling +0.0)` and `(ceiling -0.0)` will need to return 1.0
* mixed-mode arithmetic comparisons can be made consistent with that re-interpretation using a run-time mode switch in the mixed-mode contagion routines
* `(number->string +0.0)` returns `"1e-999"`
* `(number->string -0.0)` returns `"1e-0999"`
* `(string->number "1e-0999")` returns the equivalent of -0.0 (for write/read invariance)

The last three aren't necessary for conformance, but it would be confusing for 0.0 to print as 0.0 when `(zero? 0.0)` is false.

The R7RS requires the following procedures to accept inexact as well as exact integer arguments, but also allows them to be extended to accept non-integer arguments:
```
odd?
even?
floor/
floor-quotient
floor-remainder
truncate/
truncate-quotient
truncate-remainder
quotient
remainder
modulo
gcd
lcm
```

Another possibility is to regard +0.0 and -0.0 as very small irrational or even infinitesimal numbers.  We have a lot of freedom here, because the R7RS specification of `exact` says it "may return a rational approximation, or may report an implementation violation" when given an inexact real that is not an integer.