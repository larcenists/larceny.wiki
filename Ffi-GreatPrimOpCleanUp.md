== The Great Primop Cleanup ==

In Larceny, a _primop_ is one of the functions that can be performed by an `op1`, `op2`, `op2imm`, or `op3` instruction.  Most primops correspond to basic Scheme procedures that operate in constant time.

In the original version of Larceny, the machine code generated for a primop was responsible for performing all runtime safety checks that are expected of the corresponding Scheme procedure.  Later, to expose these runtime checks to compiler optimization, we added trusted and semi-trusted versions for the most common primops, while retaining the fully checked versions of the primops.

Twobit relies on a compiler table (`Compiler/common.imp.sch`) that guards the most common primops with explicit runtime checks.  Only the trusted versions of those primops are ever called, so the other versions can be dropped from our code generators along with any supporting code.  For some targets (Larceny/x86, Petit Larceny, and Common Larceny) the trusted version is often the same as the untrusted version, which means the runtime checks are being performed twice when Twobit cannot remove them through optimization, and are being performed once when Twobit has proved they don't need to be performed at all.

Cleaning this up will simplify our code generators, make them more reliable (since there will be less code to test), and make programs run faster.  It will also simplify implementation of many procedures introduced by the draft R6RS.

For the heap-allocated data structures, the only primops we really need are:
<pre><code>
cons
pair?
car:pair
cdr:pair

make-cell
cell-ref:trusted
cell-set!:trusted
cell-set!:nwb

make-procedure:trusted
procedure?
procedure-length:fun
procedure-ref:trusted
procedure-set!:trusted

make-vector-like:trusted
vector-like?
vector-like-length:vec
vector-like-ref:trusted
vector-like-set!:trusted
vector-like-set!:nwb
vector-like-cas!:trusted

vector?
rectnum?
ratnum?
symbol?
port?
structure?

make-bytevector-like:trusted
bytevector-like?
bytevector-like-length:bvl
bytevector-like-ref:trusted
bytevector-like-ref16:trusted
bytevector-like-ref32:trusted
bytevector-like-ref64:trusted
bytevector-like-set!:trusted
bytevector-like-set16!:trusted
bytevector-like-set32!:trusted
bytevector-like-set64!:trusted
bytevector-like-cas64!:trusted

bytevector?
flonum?
compnum?
bignum?

make-string:trusted
string?
string-length:str
string-ref:trusted
string-set!:trusted
</code></pre>
Note: the names listed above are internal names, which may be different for different target architectures.  The external names, which are used by Twobit (and not seen by the back ends) begin with a dot.

Strings are a special case because they may not be bytevector-like on all target architectures.  Even if they were, they would be different from other bytevector-like objects because they may contain fully boxed immediates.

We also need:
<pre><code>
char?
fixnum?

integer->char:trusted
char->integer:chr

<:fix:fix
=:fix:fix
>:fix:fix
<=:fix:fix
>=:fix:fix

+:idx:idx
-:idx:idx
*:idx:idx

+:fix:fix
-:fix:fix
*:fix:fix
fxdiv:fix:fix
fxmod:fix:fix
fxnot:fix:fix
fxand:fix:fix
fxior:fix:fix
fxxor:fix:fix

<:flo:flo
=:flo:flo
>:flo:flo
<=:flo:flo
>=:flo:flo
<>:flo:flo

+:flo:flo
-:flo:flo
*:flo:flo
/:flo:flo
</code></pre>
The above list is subject to revision, of course, but it would be good to support all of the above primops on all target architectures.  Target-specific local optimization would then make it possible to avoid boxing some intermediate results of arithmetic calculations.
