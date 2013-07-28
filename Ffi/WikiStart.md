= The Larceny Project Wiki =

h2. Main Larceny Web Site

To download executable versions of Larceny, please go to Larceny's main web site:
[www.larcenists.org](http://www.larcenists.org/).

Larceny's Trac site, which includes the page you are reading, is used by Larceny's developers and by advanced users who want to build the latest version or a customized version of Larceny.  This Trac site is also the right place for any user to report a bug in Larceny.

h2. Bug/Ticket Submissions

If you're here to report a bug, you'll have to log in, because we've been getting too much ticket spam.  [https://t-guest:guest@trac.ccs.neu.edu/trac/larceny/login Log in] with user name "t-guest" and password "guest", and the "New Ticket" button will appear up at the top.  If you're a developer of Larceny, see AddingUsers.


h2. Developer Resources

You can
 * [SvnHttpCheckout check out the source code] via anonymous http
 * browse the [source:trunk/larceny_src source code]
 * browse the [log:trunk/larceny_src revision log].
More general instructions on accessing the repository are at SvnCheckout.

Larceny is built and tested nightly on several machines.  You can view the raw [summary log files](http://larceny.ccs.neu.edu/nightly/) for the previous night's build.  ([CDash](http://larceny.ccs.neu.edu/dart/index.php?project=Larceny) used to provide a much better view, with history, but we need to move that system to new host hardware (see also MoreAboutCdash).)   Currently we still have to do some ReleasePackaging manually before a release, but we hope to integrate that into the autobuild process eventually.

[Documentation](http://larceny.ccs.neu.edu/doc) is also autobuilt nightly.  If you think an error is occurring, check the [documentation build log](http://larceny.ccs.neu.edu/doc/buildlog.html).

The [Larceny's main web site](http://www.larcenists.org/) may be of interest if you are a user (or a developer pretending to be a user).

If you are writing code that will go into Larceny, please follow Larceny's CodingStandards.

We also have a user mailing list: [https://lists.ccs.neu.edu/bin/listinfo/larceny-users larceny-users@lists.ccs.neu.edu]


h2. Development Plan

 * FeaturesTodo for the next few releases
 * RationalizingLarceny

----
 
h2. Help with Trac

 * TracGuide --  Built-in Documentation
 * [The Trac project](http://projects.edgewall.com/trac/) -- Trac Open Source Project
 * [Trac FAQ](http://projects.edgewall.com/trac/wiki/TracFaq) -- Frequently Asked Questions
 * TracSupport --  Trac Support

h2. Help with Subversion
 * SvnBranchThenMerge
 * Vendor branches: http://svnbook.red-bean.com/en/1.0/ch07s04.html

For a complete list of local wiki pages, see TitleIndex.


