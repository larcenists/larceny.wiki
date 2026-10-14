We have been using [asciidoc](http://www.methods.co.nz/asciidoc/) to produce Larceny's
user manual.

To Will's surprise, that tool chain still works well enough to produce documentation.

Issues:
 * The link given above is now dead; see more about this below.
 * The macro definition syntax is horrid, making macro definitions fragile.
 * Index.  How do we format entries so we get a
    nice index of all of the procedures at the end of the
   document?
 * Felix was able to produce an automatic table of contents by going through the docbook build path rather than the built in html generation path, but that uses `a2x`, which no longer works. (Or does it? It looks as though a2x version 10.2.0 is working well enough to produce a user manual.)

Current status of [asciidoc](https://asciidoc.org/):
 * It has a new web page, and the link immediately above should work.
 * The version we've been using to produce Larceny's manuals is now considered a legacy toolchain; it does not handle the current asciidoc syntax.
 * Which means we'd have to convert the syntax to use any of the now-current [asciidoc processors](https://gitlab.eclipse.org/eclipse-wg/asciidoc-wg/asciidoc.org/-/blob/main/awesome-asciidoc.adoc#convert)
 * It's been 9 years since the most recent project activity at the [SourceForge web page for asciidoc](https://sourceforge.net/projects/asciidoc/), but that web page links to some more active projects.
 * The [Asciidoctor](https://sourceforge.net/projects/asciidoctor.mirror/) and [Asciidoctor PDF](https://sourceforge.net/projects/asciidoctor-pdf.mirror/) web pages describe versions that are still being maintained.

[DocBook](https://docbook.org/) was rewritten in November 2025. The previous version has been archived, and documentation is available.

a2x version 10.2.0 is a two-line shell script that uses python3 to run an asciidoc.a2x library module as a script. [Its documentation](https://asciidoc-py.github.io/a2x.1.html) links to the [asciidoc-py](https://github.com/asciidoc-py/asciidoc-py) GitHub repository, which appears to show the current version as 10.2.1.
