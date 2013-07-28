= reStructuredText Support in Trac =

Trac supports using _reStructuredText_ (RST) as an alternative to wiki markup in any context WikiFormatting is used.

From the reStucturedText webpage:
 "_reStructuredText is an easy-to-read, what-you-see-is-what-you-get plaintext markup syntax and parser   system. It is useful for in-line program documentation (such as Python docstrings), for quickly creating  simple web pages, and for standalone documents. reStructuredText is designed for extensibility for  specific application domains. _"

h3. Requirements
Note that to activate RST support in Trac, the python docutils package must be installed. 
If not already available on your operating system, you can download it at the [RST Website](http://docutils.sourceforge.net/rst.html).

h3. More information on RST

 * reStructuredText Website -- http://docutils.sourceforge.net/rst.html
 * RST Quick Reference -- http://docutils.sourceforge.net/docs/rst/quickref.html

----

h2. Using RST in Trac
To specify that a block of text should be parsed using RST, use the _rst_ processor. 

h3. TracLinks in reStructuredText

 * Trac provides a custom RST reference-directive 'trac' to allow TracLinks from within RST text.

 Example:
<pre><code>{
 {{{
 #!rst
 This is a reference to |a ticket|

 .. |a ticket| trac:: #42
 }}}
 </code></pre>

 For a complete example of all uses of the _trac_-directive, please see WikiRestructuredTextLinks. 


 * Trac allows an even easier way of creating TracLinks in RST, using the custom _:trac:_ link naming scheme.

 Example:
 <pre><code>
 {{{
 #!rst
 This is a reference to ticket `#12`:trac:

 To learn how to use Trac, see `TracGuide`:trac:
 }}}
 </code></pre>

h3. Syntax highlighting in reStructuredText

There is a directive for doing TracSyntaxColoring in ReST as well. The directive is called
code-block

Example

<pre><code>
{{{
#!rst

.. code-block:: python

 class Test:

    def TestFunction(self):
        pass

}}}
</code></pre>

Will result in the below.

<pre><code>
#!rst

.. code-block:: python

 class Test:

    def TestFunction(self):
        pass

</code></pre>

h3. Wiki Macros in reStructuredText

For doing [TracWikiMacros Wiki Macros] in ReST you use the same directive as for syntax highlighting i.e
code-block. To work you must use a version of trac that has #801 applied. 

h3. Wiki Macro Example

<pre><code>
{{{
#!rst

.. code-block:: HelloWorld
 
   Something I wanted to say


}}}
</code></pre>

Will result in the below:

    [[HelloWorld(Something I wanted to say)]]

Or a more concise WikiMacro like syntax is also available:

<pre><code>
{{{
#!rst

:code-block:`HelloWorld:Something I wanted to say`
}}}
</code></pre>

h3. Bigger ReST Example
The example below should be mostly self-explanatory:
<pre><code>
#!html
<pre class="wiki">{{{
#!rst
FooBar Header
=============
reStructuredText is **nice**. It has its own webpage_.

A table:

=====  =====  ======
   Inputs     Output
------------  ------
  A      B    A or B
=====  =====  ======
False  False  False
True   False  True
False  True   True
True   True   True
=====  =====  ======

RST TracLinks
-------------

See also ticket `#42`:trac:.

.. _webpage: http://docutils.sourceforge.net/rst.html
}}}</pre>
</code></pre>


Results in:
<pre><code>
#!rst
FooBar Header
=============
reStructuredText is **nice**. It has its own webpage_.

A table:

=====  =====  ======
   Inputs     Output
------------  ------
  A      B    A or B
=====  =====  ======
False  False  False
True   False  True
False  True   True
True   True   True
=====  =====  ======

RST TracLinks
-------------

See also ticket `#42`:trac:.

.. _webpage: http://docutils.sourceforge.net/rst.html
</code></pre>


----
See also: WikiRestructuredTextLinks, WikiProcessors, WikiFormatting

