= Fine grained permissions =

Before Trac 0.11, it was only possible to define fine-grained permissions checks on the repository browser sub-system.

Since 0.11, there's a general mechanism in place that allows custom permission policy plugins to grant or deny any action on any kind of Trac resources, even at the level of specific versions of such resources.

h2. Permission Policies

h3. AuthzPolicy

An example policy based on an Authz-style system has been added. See
[source:trunk/sample-plugins/permissions/authz_policy.py] for details. (See also [source:trunk/sample-plugins/permissions] for more samples.)

 - Install [ConfigObj](http://www.voidspace.org.uk/python/configobj.html) (required).
 - Copy this file in your plugins directory
 - Plonk a [authzpolicy.conf](http://swapoff.org/files/authzpolicy.conf) file somewhere. FIXME: what does _plonk_ mean? ;-)
 - Update your `trac.ini`:
<pre><code>
[trac]
...
permission_policies = AuthzPolicy, DefaultPermissionPolicy

[authz_policy]
authz_file = /some/trac/env/conf/authzpolicy.conf

[components]
...
authz_policy = enabled
</code></pre>

Note that the order in which permission policies are specified is quite critical, 
as policies will be examined in the sequence provided.

A policy will return either `True`, `False` or `None` for a given permission check.
Only if the return value is `None` will the _next_ permission policy be consulted.
If no policy explicitly grants the permission, the final result will be `False` 
(i.e. no permission).

For example, if the `authz_file` contains:
<pre><code>
[wiki:WikiStart@*]
* = VIEW

[wiki:PrivatePage@*]
john = VIEW
* =
</code></pre>
and the default permissions are set like this:
<pre><code>
john           WIKI_VIEW
jack           WIKI_VIEW
# anonymous has no WIKI_VIEW
</code></pre>

Then: 
 - All versions of WikiStart will be viewable by everybody (including anonymous)
 - PrivatePage will be viewable only by john
 - other pages will be viewable only by john and jack


h3. mod_authz_svn-like permission policy

At the time of this writing, the old fine grained permissions system from Trac 0.10 and before used for restricting access to the repository has not yet been converted to a permission policy component, but from the user point of view, this makes little if no differences.

That kind of fine-grained permission control needs a definition file, which is the one used by Subversion's mod_authz_svn. 
More information about this file format and about its usage in Subversion is available in the [Subversion Book (Per-Directory Access Control)](http://svnbook.red-bean.com/svnbook/book.html#svn-ch-6-sect-4.4.2).

Example:
<pre><code>
[/]
* = r

[/branches/calc/bug-142]
harry = rw
sally = r

[/branches/calc/bug-142/secret]
harry =
</code></pre>

 * */* = _Everyone has read access by default_
 * */branches/calc/bug-142* = _harry has read/write access, sally read only_
 * */branches/calc/bug-142/secret* = _harry has no access, sally has read access (inherited as a sub folder permission)_

h4. Trac Configuration

To activate fine grained permissions you __must__ specify the `authz_file` option in the `[trac]` section of trac.ini. If this option is set to null or not specified the permissions will not be used.

<pre><code>
[trac]
authz_file = /path/to/svnaccessfile
</code></pre>

if you want to support the use of the `[`_modulename_`:/`_some_`/`_path_`]` syntax within the `authz_file`, add 

<pre><code>
authz_module_name = modulename
</code></pre>

where _modulename_ refers to the same repository indicated by the `repository_dir` entry in the `[trac]` section.

*Note:* Usernames inside the Authz file __must__ be the same as those used inside trac. 

h4. Subversion Configuration

The same access file is typically applied to the corresponding Subversion repository using an Apache directive like this:
<pre><code>
<Location /repos>
  DAV svn
  SVNParentPath /usr/local/svn

  # our access control policy
  AuthzSVNAccessFile /path/to/svnaccessfile
</Location>
</code></pre>

For information about how to restrict access to entire projects in a multiple project environment see [trac:wiki:TracMultipleProjectsSVNAccess]

----
See also: TracPermissions

