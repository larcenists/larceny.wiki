= Trac Plugins =
[[TracGuideToc]]

Since version 0.9, Trac supports plugins that extend the built-in functionality. The plugin functionality is based on the [component architecture](http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture).

h2. Requirements

To use egg based plugins in Trac, you need to have [setuptools](http://peak.telecommunity.com/DevCenter/setuptools) (version 0.6) installed.

To install `setuptools`, download the bootstrap module [ez_setup.py](http://peak.telecommunity.com/dist/ez_setup.py) and execute it as follows:
<pre><code>
$ python ez_setup.py
</code></pre>

If the `ez_setup.py` script fails to install the setuptools release, you can download it from [PyPI](http://www.python.org/pypi/setuptools) and install it manually.

Plugins can also consist of a single `.py` file dropped into either the environment or global `plugins` directory _(since [milestone:0.10])_.

h2. Installing a Trac Plugin

h3. For a Single Project

Plugins are packaged as [Python eggs](http://peak.telecommunity.com/DevCenter/PythonEggs). That means they are ZIP archives with the file extension `.egg`. 

If you have downloaded a source distribution of a plugin, and want to build the `.egg` file, follow this instruction:
 * Unpack the source. It should provide a setup.py. 
 * Run:
<pre><code>
$ python setup.py bdist_egg
</code></pre>

Then you will have a *.egg file. Examine the output of running python to find where this was created.

Once you have the plugin archive, you need to copy it into the `plugins` directory of the [wiki:TracEnvironment project environment]. Also, make sure that the web server has sufficient permissions to read the plugin egg.

Note that the Python version that the egg is built with must
match the Python version with which Trac is run.  If for
instance you are running Trac under Python 2.3, but have
upgraded your standalone Python to 2.4, the eggs won't be
recognized.

h3. For All Projects

h4. With an .egg file

Some plugins (such as [SpamFilter](http://trac.edgewall.org/wiki/SpamFilter)) are downloadable as a `.egg` file which can be installed with the `easy_install` program:
<pre><code>
easy_install TracSpamFilter
</code></pre>

If `easy_install` is not on your system see the Requirements section above to install it.  Windows users will need to add the `Scripts` directory of their Python installation (for example, `C:\Python23\Scripts`) to their `PATH` environment variable (see [easy_install Windows notes](http://peak.telecommunity.com/DevCenter/EasyInstall#windows-notes) for more information).

If Trac reports permission errors after installing a zipped egg and you would rather not bother providing a egg cache directory writable by the web server, you can get around it by simply unzipping the egg. Just pass `--always-unzip` to `easy_install`:
<pre><code>
easy_install --always-unzip TracSpamFilter-0.2.1dev_r5943-py2.4.egg
</code></pre>
You should end up with a directory having the same name as the zipped egg (complete with `.egg` extension) and containing its uncompressed contents.

Trac also searches for globally installed plugins under `$PREFIX/share/trac/plugins` _(since 0.10)_.

h4. From source

`easy_install` makes installing from source a snap. Just give it the URL to either a Subversion repository or a tarball/zip of the source:
<pre><code>
easy_install http://svn.edgewall.com/repos/trac/sandbox/spam-filter
</code></pre>

h4. Enabling the plugin
Unlike plugins installed per-environment, you'll have to explicitly enable globally installed plugins via [wiki:TracIni trac.ini]. This is done in the `[components]` section of the configuration file, for example:
<pre><code>
[components]
tracspamfilter.* = enabled
</code></pre>

The name of the option is the Python package of the plugin. This should be specified in the documentation of the plugin, but can also be easily discovered by looking at the source (look for a top-level directory that contains a file named `__init__.py`.)

Note: After installing the plugin, you need to restart your web server.

h2. Setting up the Plugin Cache

Some plugins will need to be extracted by the Python eggs runtime (`pkg_resources`), so that their contents are actual files on the file system. The directory in which they are extracted defaults to the home directory of the current user, which may or may not be a problem. You can however override the default location using the `PYTHON_EGG_CACHE` environment variable.

To do this from the Apache configuration, use the `SetEnv` directive as follows:
<pre><code>
SetEnv PYTHON_EGG_CACHE /path/to/dir
</code></pre>

This works whether you are using the [wiki:TracCgi CGI] or the [wiki:TracModPython mod_python] front-end. Put this directive next to where you set the path to the [wiki:TracEnvironment Trac environment], i.e. in the same `<Location>` block.

For example (for CGI):
<pre><code>
 <Location /trac>
   SetEnv TRAC_ENV /path/to/projenv
   SetEnv PYTHON_EGG_CACHE /path/to/dir
 </Location>
</code></pre>

or (for mod_python):
<pre><code>
 <Location /trac>
   SetHandler mod_python
   ...
   SetEnv PYTHON_EGG_CACHE /path/to/dir
 </Location>
</code></pre>

 _Note: this requires the `mod_env` module_

For [wiki:TracFastCgi FastCGI], you'll need to `-initial-env` option, or whatever is provided by your web server for setting environment variables. 

 _Note: that if you already use -initial-env to set the project directory for either a single project or parent you will need to add atleast one environment variable inside trac.fcgi as expressed in the example on [wiki:TracFastCgi TracFastCgi].

h3. About hook scripts

If you have set up some subversion hook scripts that call the Trac engine - such as the post-commit hook script provided in the `/contrib` directory - make sure you define the `PYTHON_EGG_CACHE` environment variable within these scripts as well.

h2. Troubleshooting

h3. Is setuptools properly installed?

Try this from the command line:
<pre><code>
$ python -c "import pkg_resources"
</code></pre>

If you get *no output*, setuptools *is* installed. Otherwise, you'll need to install it before plugins will work in Trac.

h3. Did you get the correct version of the Python egg?

Python eggs have the Python version encoded in their filename. For example, `MyPlugin-1.0-py2.4.egg` is an egg for Python 2.4, and will *not* be loaded if you're running a different Python version (such as 2.3 or 2.5).

Also, verify that the egg file you downloaded is indeed a ZIP archive. If you downloaded it from a Trac site, chances are you downloaded the HTML preview page instead.

h3. Is the plugin enabled?

If you install a plugin globally (i.e. _not_ inside the `plugins` directory of the Trac project environment) you will have to explicitly enable it in [TracIni trac.ini]. Make sure that:
 * you actually added the necessary line(s) to the `[components]` section
 * the package/module names are correct
 * the value is “enabled", not e.g. “enable”

h3. Check the permissions on the egg file

Trac must be able to read the file. 

h3. Check the log files

Enable [wiki:TracLogging logging] and set the log level to `DEBUG`, then watch the log file for messages about loading plugins.

h3. Verify you have proper permissions

Some plugins require you have special permissions in order to use them. WebAdmin, for example, requires the user to have TRAC_ADMIN permissions for it to show up on the navigation bar.

h3. Is the wrong version of the plugin loading?

If you put your plugins inside plugins directories, and certainly if you have more than one project, you need to make sure that the correct version of the plugin is loading. Here are som basic rules:
 * Only one version of the plugin can be loaded for each running Trac server (ie. each Python process). The Python namespaces and module list will be shared, and it cannot handle duplicates. Whether a plugin is `enabled` or `disabled` makes no difference.
 * A globally installed plugin (typically `setup.py install`) will override any version in global or project plugins directories. A plugin from the global plugins directory will be located before any project plugins directory.
 * If your Trac server hosts more than one project (as with `TRAC_ENV_PARENT_DIR` setups), then having two versions of a plugin in two different projects will give uncertain results. Only one of them will load, and the one loaded will be shared by both projects. Trac will load the first found - basically from the project that receives the first request.
 * Having more than one version listed inside Python site-packages is fine (ie. installed with `setup.py install`) - setuptools will make sure you get the version installed most recently. However, don't store more than one version inside a global or project plugins directory - neither version number nor installed date will matter at all. There is no way to determine which one will be located first when Trac searches the directory for plugins.

h3. If all of the above failed

OK, so the logs don't mention plugins, the egg is readable, the python version is correct _and_ the egg has been installed globally (and is enabled in the trac.ini) and it still doesn't work or give any error messages or any other indication as to why? Hop on the IrcChannel and ask away.

----
See also TracGuide, [plugin list](http://trac.edgewall.org/wiki/PluginList), [component architecture](http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture)
