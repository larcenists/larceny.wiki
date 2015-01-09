  1. To clone Larceny's source code into a local repository on your machine:
<pre><code>
% git clone https://github.com/larcenists/larceny
</code></pre>
  1. To combine the above with an automated build and basic test, copy the [<code>checkout-git</code>](https://github.com/larcenists/larceny/blob/master/test/Scripts/checkout-git) script into a file whose name describes the system you want to build:
<pre><code>
% cp larceny/test/Scripts/checkout-git checkout-larceny-macosx-native
% cp larceny/test/Scripts/checkout-git checkout-larceny-linux86-native
% cp larceny/test/Scripts/checkout-git checkout-larceny-linux86-petit
</code></pre>
