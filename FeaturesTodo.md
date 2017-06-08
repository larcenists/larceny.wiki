# Features to add, things to do

## v2.xx
 * FFI
   * repair FFI bit rot: [[FfiTodo]]
   * implement FFI for ARMv7
 * clean up C code
 * add another build host

## v1.xx
 * improve [[ARMv7 code generator|FenceArm]]
 * [[GreatPrimOpCleanUp]]
 * [[TwobitCompilerTodo]]
 * propose new SRFIs
   * R7RS naming convention for SRFIs
   * R7RS file naming conventions

## v1.3
 * add [R7RS Red Edition](http://trac.sacrideo.us/wg/wiki/RedEdition) libraries and tests (done)
 * add new SRFIs, especially SRFIs proposed for [Orange Edition](http://trac.sacrideo.us/wg/wiki/OrangeDocket):
   * SRFI 141 (integer division)
   * SRFI 142 (bitwise operations), almost identical to SRFI 151
   * SRFI 143 (fixnums)
   * SRFI 144 (flonums), not yet final
   * SRFI 151 (bitwise operations), not yet final, supersedes SRFI 142
   * SRFI 122 (intervals and arrays)
   * SRFI 146 (immutable maps), not yet final
 * update benchmarks
   * add R7RS Red Edition benchmarks
   * run benchmarks on ARMv7

## v0.99
 * [[R7RS conversion|R7RSconversion]]
 * SRFI 100 and above

## v0.98
 * first steps toward [[R7RS conversion|R7RSconversion]]
   * [[lexical syntax|LexicalConversion]]
   * <code>define-library</code>
   * new procedures
   * revised semantics for old procedures
 * some important new SRFIs
   * SRFI 112
   * SRFI 113
   * SRFI 114
 * preliminary version of regional garbage collector
   * rewrite hash tables to eliminate long vectors

## v0.97
 * [[CommonLarcenyTodo]]
 * Educational Support
 * SRFI 97
 * SRFI 99
 * SLIB (done as of v0.962)
 * [[SchemeNow]]
 * [[WhyTwobitIsSlow]]
 * [[ArithmeticConversion]]

# Lower priorities

## CommonLarcenyTodo

## Educational Support
 * [[BeginnerLanguage]]
 * Stepper
 * Editor

## Felix's research
 * [[GarbageFirstTodo]]

## look into these as time permits
 * [[LibrariesTodo]]
 * [[InlineNativeAssemblyInMacscheme]]
 * alternative representations for strings (needed by regional collector)
 * reader customization
 * Left over from v0.92 and v0.93 (possibly done by now):
   * [[RationalizeHeapsTodo]]
   * [[SassyTodo]]
   * [[SassyBackendTodo]]
   * [[PerformanceTodo]]
 * [[TopLevel]]
 * [[SemanticsConversion]]
 * [[RepresentationInference]]
 * [[DeveloperManualTodo]]