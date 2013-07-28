The source code for every public release of Larceny should be tagged in Larceny's Subversion repository.

Suppose the revision you want to tag is <revision> (e.g. 5675) and the usual path to the Subversion repository looks like `<path>/svn-archives/trunk/larceny_src`.
Then the tagging is done in two steps that look like:
<pre><code>
% svn mkdir <path>/svn-archives/tags/release-0-963 \
    -m "Tagging Larceny 0.963 release."


% svn copy -r <revision> \
    <path>/svn-archives/trunk/larceny_src   \
    <path>/svn-archives/tags/release-0-963  \
    -m "Tagging Larceny 0.963 release."
</code></pre>

