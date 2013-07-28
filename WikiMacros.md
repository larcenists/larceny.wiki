=  Wiki Macros =
Trac macros are plugins to extend the Trac engine with custom 'functions' written in Python. A macro inserts dynamic HTML data in any context supporting WikiFormatting.

Another kind of macros are WikiProcessors. They typically deal with alternate markup formats and representation of larger blocks of information (like source code highlighting).

h2. Using Macros
Macro calls are enclosed in two _square brackets_. Like python functions, macros can also have arguments, a comma separated list within parentheses. 

h3. Examples

<pre><code>
 [[Timestamp]]
</code></pre>
Display:
 [[Timestamp]]

<pre><code>
 [[HelloWorld(Testing)]]
</code></pre>
Display:
 [[HelloWorld(Testing)]]

h2. Available Macros

_Note that the following list will only contain the macro documentation if you've not enabled `-OO` optimizations, or not set the `PythonOptimize` option for [wiki:TracModPython mod_python]._

[[MacroList]]

h2. Macros from around the world
The [Trac Project](http://projects.edgewall.com/trac/) has a section dedicated to user-contributed macros, [MacroBazaar](http://projects.edgewall.com/trac/wiki/MacroBazaar). If you're looking for new macros, or have written new ones to share with the world, don't hesitate adding it to the [MacroBazaar](http://projects.edgewall.com/trac/wiki/MacroBazaar) wiki page.

----

h2. Developing Custom Macros
Macros, like Trac itself, are written in the [Python programming language](http://www.python.org/). They are very simple modules, identified by the filename and should contain a single _entry point_ function. Trac will display the returned data inserted into the HTML where the macro was called.

It's easiest to learn from an example:
<pre><code>
#!python
# MyMacro.py -- The world's simplest macro

def execute(hdf, args, env):
    return "Hello World called with args: %s" % args
</code></pre>

You can also use the environment (`env`) object, for example to access configuration data and the database, for example:
<pre><code>
#!python
def execute(hdf, txt, env):
    return env.get_config('trac', 'repository_dir')
</code></pre>

Note that since version 0.9, wiki macros can also be written as TracPlugins. This gives them some capabilities than “classic” macros do not have, such as directly access the HTTP request.

For more information about developing macros, see the [development resources](http://projects.edgewall.com/trac/wiki/TracDev) on the main project site.

----
See also:  WikiProcessors, WikiFormatting, TracGuide
