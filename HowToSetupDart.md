(a subpage of MoreAboutDart.)

Here are the three commands Felix used to create the Dart database, in the directory `/home/pnkfelix/Dart/`:

<pre><code>
% java -jar ~/jars/DartServer.jar --createserver TestServer
...
% java -jar ~/jars/DartServer.jar --initializeserver TestServer
...
% java -jar ~/jars/DartServer.jar --create dart
...
</code></pre>

Then you apparently need to start the server for the first time.  This should probably be done only on the machine that is going to act as the Dart server (`uighur.ccs.neu.edu`).

<pre><code>
% java -jar ~/jars/DartServer.jar --initialize --refresh -refreshServer TestServer dart
...
</code></pre>

but then the documentation says shut it down via the client (this can be done on a different machine, which is why I am giving the `-s uighur.ccs.neu.edu` option below.
<pre><code>
% java -jar ~/jars/DartClient.jar -s uighur.ccs.neu.edu -q dart
...
</code></pre>

and then restart the server the normal way:
<pre><code>
% java -jar ~/jars/DartServer.jar TestServer dart
...
</code></pre>



