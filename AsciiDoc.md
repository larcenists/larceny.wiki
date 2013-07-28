lPnkFelix spent a while playing with a combination of 
[html2text (markdown specialized)](http://www.aaronsw.com/2002/html2text/)
and [asciidoc](http://www.methods.co.nz/asciidoc/) to turn Larceny's old
html based user manual (see source:trunk/larceny_doc/manual/), and he's reasonably happy
with the results.

Issues so far:
 * Authors.  Only one author per document???  (You can work around this in the .conf, but honestly!!!)
 * Speed.  Is there any way to break the document up into pieces that 
    will be processed separately (rather than just include'd?)
 *  Extension.  How can we write our own macro extension for
    e.g. `proc:get-output-string[]`?  What does this buy us, and
    is it worth doing?  (Currently I'm working around this by
    adopting a `WikiLanguage` for the links,
    e.g. `ProcGetOutputString`, but this is getting annoying)
    * PnkFelix is making progress on figuring out how to define a larcenydoc.conf with our own macros.
    * But its questionable whether we want to go down this road; one of our goals is to not require experts
      in the tool we choose.
 * Index.  How do I need to format entries so that we get a
    nice index of all of the procedures at the end of the
   document?
   * It wasn't too hard getting an automatic table of contents, at least, once I figured how to go through the docbook build path rather than the built in html generation path.

Anyway, I'm going to attach the generated PDF file, just so people get a feeling for what this generated with (relatively) little work.

