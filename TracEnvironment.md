= The Trac Environment =

Trac uses a directory structure and a database for storing project data. The directory is referred to as the “environment”.

h2. Creating an Environment

A new Trac environment is created using  [wiki:TracAdmin trac-admin]:
<pre><code>
$ trac-admin /path/to/myproject initenv
</code></pre>

[wiki:TracAdmin trac-admin] will ask you for the name of the project, the
database connection string (explained below), and the type and path to
your source code repository.

_Note: The web server user will require file system write permission to 
the environment directory and all the files inside. Please remember to set
the appropriate permissions. The same applies to the Subversion repository 
Trac is eventually using, although Trac will only require read access as long 
as you're not using the BDB file system._

h2. Database Connection Strings

Since version 0.9, Trac supports both [SQLite](http://sqlite.org/) and
[PostgreSQL](http://www.postgresql.org/) database backends.  Preliminary
support for [MySQL](http://mysql.com/) was added in 0.10.  The default is
to use SQLite, which is probably sufficient for most projects. The database
file is then stored in the environment directory, and can easily be 
[wiki:TracBackup backed up] together with the rest of the environment.

h3. Embedded SQLite Connection String
The connection string for an embedded SQLite database is:
<pre><code>
sqlite:db/trac.db
</code></pre>

h3. PostgreSQL Connection String
If you want to use PostgreSQL or MySQL instead, you'll have to use a
different connection string. For example, to connect to a PostgreSQL
database on the same machine called `trac`, that allows access to the
user `johndoe` with the password `letmein`, use:
<pre><code>
postgres://johndoe:letmein@localhost/trac
</code></pre>
_Note that due to the way the above string is parsed, the "/" and "@" characters cannot be part of the password._

If PostgreSQL is running on a non-standard port (for example 9342), use:
<pre><code>
postgres://johndoe:letmein@localhost:9342/trac
</code></pre>

On UNIX, you might want to select a UNIX socket for the transport,
either the default socket as defined by the PGHOST environment variable:
<pre><code>
postgres://user:password@/database
</code></pre>
or a specific one:
<pre><code>
postgres://user:password@/database?host=/path/to/socket/dir
</code></pre>

Note that with PostgreSQL you will have to create the database before running
`trac-admin initenv`.

See the [PostgreSQL documentation](http://www.postgresql.org/docs/) for detailed instructions on how to administer [PostgreSQL](http://postgresql.org).
Generally, the following is sufficient to create a database user named `tracuser`, and a database named `trac`.
<pre><code>
createuser -U postgres -E -P tracuser
createdb -U postgres -O tracuser -E UTF8 trac
</code></pre>
When running `createuser` you will be prompted for the password for the user 'tracuser'. This new user will not be a superuser, will not be allowed to create other databases and will not be allowed to create other roles. These privileges are not needed to run a trac instance. If no password is desired for the user, simply remove the `-P` and `-E` options from the `createuser` command.  Also note that the database should be created as UTF8. LATIN1 encoding causes errors trac's use of unicode in trac.  SQL_ASCII also seems to work.

Under some default configurations (debian) one will have run the `createuser` and `createdb` scripts as the `postgres` user.  For example:
<pre><code>
sudo su - postgres -c 'createuser -U postgres -S -D -R -E -P tracuser'
sudo su - postgres -c 'createdb -U postgres -O tracuser -E UTF8 trac'
</code></pre>

Trac uses the `public` schema by default but you can specify a different schema in the connection string:
<pre><code>
postgres://user:pass@server/database?schema=yourschemaname
</code></pre>

h3. MySQL Connection String

If you want to use MySQL instead, you'll have to use a
different connection string. For example, to connect to a MySQL
database on the same machine called `trac`, that allows access to the
user `johndoe` with the password `letmein`, the mysql connection string is:
<pre><code>
mysql://johndoe:letmein@localhost:3306/trac
</code></pre>

h2. Source Code Repository

You'll first have to provide the _type_ of your repository (e.g. `svn` for Subversion,
which is the default), then the _path_ where the repository is located.

If you don't want to use Trac with a source code repository, simply leave the _path_ empty
(the _type_ information doesn't matter, then).

For some systems, it is possible to specify not only the path to the repository,
but also a _scope_ within the repository. Trac will then only show information
related to the files and changesets below that scope. The Subversion backend for
Trac supports this; for other types, check the corresponding plugin's documentation.

Example of a configuration for a Subversion repository:
<pre><code>
[trac]
repository_type = svn
repository_dir = /path/to/your/repository
</code></pre>

The configuration for a scoped Subversion repository would be:
<pre><code>
[trac]
repository_type = svn
repository_dir = /path/to/your/repository/scope/within/repos
</code></pre>

h2. Directory Structure

An environment directory will usually consist of the following files and directories:

 * `README` - Brief description of the environment.
 * `VERSION` - Contains the environment version identifier.
 * `attachments` - Attachments to wiki pages and tickets are stored here.
 * `conf`
   * `trac.ini` - Main configuration file. See TracIni.
 * `db`
   * `trac.db` - The SQLite database (if you're using SQLite).
 * `plugins` - Environment-specific [wiki:TracPlugins plugins] (Python eggs, since [milestone:0.10])
 * `templates` - Custom environment-specific templates.
   * `site_css.cs` - Custom CSS rules.
   * `site_footer.cs` - Custom page footer.
   * `site_header.cs` - Custom page header.
 * `wiki-macros` - Environment-specific [wiki:TracWikiMacros Wiki macros].

  *Note: don't confuse a Trac environment directory with the source code repository directory.
It happens that the above structure is loosely modelled after the Subversion repository directory 
structure, but they are not and _must not_ be located at the same place.*

----
See also: TracAdmin, TracBackup, TracIni, TracGuide

