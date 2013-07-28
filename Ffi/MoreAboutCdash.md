== New Documentation ==

Felix never got around to documenting CDash.  What follows is extracted from the MoreAboutDart page, as updated by Will to reflect his understanding of the current state of disrepair.

h3. Nightly Builds

Nightly builds are performed on several different machines.
  * FYI: `crontab -l` lists the current user's crontab, and `crontab -e` edits a copy of the current user's crontab file and installs the copy as their crontab when editing is complete.  (Also the only way to remove all lines from a crontab is `crontab -r`, according to the `crontab` man page.) 
  * Each nightly build uses the anonymous svn web service to checkout a copy of the source code.
    * The anonymous svn web service is hosted by CCIS Systems.  
    * If you are adding a new machine, you need to check whether the machine can checkout a copy of the source normally.
    * Right now if the machine has not accepted the CCIS certificate then the `svn co` will prompt the user for input, causing the script to block.  To fix that, you can do a manual checkout on the machine in question, indicating permanent acceptance of the CCIS certificate.
  * The machines (and directory where you can find the nightly builds)
    * artichoke: `/home/henchman/larcenytest/`; look at the henchman user's crontab.
    * poblano: `/Users/henchman/larcenytest/`; look at the henchman user's crontab.
    * turkish: `/proj/will/henchman/larcenytest/`; look at `will`'s crontab.
      * The Solaris builds are special because the CCIS Subversion server has been upgraded to a version that's incompatible with the old version of Subversion that remains on our Solaris machine.  To work around that bit rot, the nightly update is performed on a Linux machine, and only the nightly build/test/benchmark are performed on our Solaris machine.
      * Zulu: `/proj/will/pnkfelix/larcenytest/`; look at the pnkfelix user's crontab while logged into Zulu.  (FIXME)
    * In the past, we have performed nightly builds on Windows and PowerPC/MacOSX machines.
      * The Windows builds were discontinued long ago because any infinite loop or other problem that occurred during the build could be resolved only by sitting in front of the physical machine.
        * Rasputin: `C:\Henchman\larcenytest\` (aka `/cygdrive/c/Henchman/larcenytest/` under Cygwin).  
        * TODO: find out from Jesse what the analogous service to `cron` is on Windows (or at least on Rasputin).
      * The PowerPC builds have been discontinued because we don't have a PowerPC machine that's always turned on; PowerPC builds can still be performed manually.
  * Each autobuild machine has a copy of a script that drives the autobuild process each night.
    * The script: [source:trunk/larceny_src/test/Scripts/checkout-svn-cdash checkout-svn-cdash]
    * Actually, the usual way that it works is that each autobuild host has _several_ symbolic links to that same script, but with specially chosen names for the link's name.
      * (Yes, this is a strange way to do things.  But it does make the purpose of each link self-evident, once they are set up accordingly.)
    * The parameters for the build (whether it should use Larceny or MzScheme as the host, whether it is a Native or Petit build, etc) are encoded in the link.
    * Then, each autobuild host has a single script (which Felix usually names `checkout-svn-mail`) that is run every night, which:
      1. Runs each of the linked scripts, submitting the resulting dart log file to the CDash server
      1. Emails Felix or Will with a very brief message saying that the nightly build occurred
         * `checkout-svn-mail` is not under source control because we don't want to make the email and server addresses public.


h2. Old Documentation

Felix plans to document CDash a bit here.

But until that happens, you can find out some somewhat outdated information about our autobuild infrastructure at MoreAboutDart.

(Felix originally set up a Dart server for continuous integration of autobuild results.  But the Dart2 server was a flaky single Java process, which meant that once any submission caused it to fail, the whole system came down with it.  After wasting time trying to fix Dart2, Felix decided to switch to the apparent successor product from KitWare: CDash.)

