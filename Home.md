AdobeHDS is a php script to join HDS fragments into flv file. you can either use __manifest__ switch or use any download manager with batch capabilities to download the fragments. __f4f extension is optional.__<br>

if you fragments are serially numbered without a base filename (1.f4f, 2.f4f.......99.f4f) then you can run the script without any parameter and it will look for the fragments in current directory and output will be saved as Joined.flv.<br>

However if your fragments are named with base filename (MyVideo-Seg1-Frag1.f4f, MyVideo-Seg1-Frag2.f4f.........MyVideo-Seg1-Frag99.f4f) then you can pass the base filename with __fragments__ parameter to the script and it will look for the fragments starting with this name and output will be saved as MyVideo-Seg1-Frag.flv.<br>

__Usage:__
<pre>php AdobeHDS.php --manifest <strong>&quot;your_manifest_url&quot;</strong> --delete</pre>
1.f4f, 2.f4f.......99.f4f
<pre>php AdobeHDS.php</pre>
MyVideo-Seg1-Frag1.f4f, MyVideo-Seg1-Frag2.f4f.........MyVideo-Seg1-Frag99.f4f
<pre>php AdobeHDS.php MyVideo-Seg1-Frag</pre>
You can use script with following switches:
<pre>
 --help              displays this help
 --debug             show debug output
 --delete            delete fragments after processing
 --fproxy            force proxy for downloading of fragments
 --play              dump live stream to stdout for piping to media player
 --rename            rename fragments sequentially before processing
 --update            update the script to current git version
 --auth      [param] authentication string for fragment requests
 --duration  [param] stop live recording after specified number of seconds
 --filesize  [param] split output file in chunks of specified size (MB)
 --fragments [param] base filename for fragments
 --manifest  [param] manifest file for downloading of fragments
 --outdir    [param] destination folder for output file
 --outfile   [param] filename to use for output file
 --parallel  [param] number of fragments to download simultaneously
 --proxy     [param] proxy for downloading of manifest
 --quality   [param] selected quality level (low|medium|high) or exact bitrate
 --referrer  [param] Referer to use for emulation of browser requests
 --start     [param] start from specified fragment
 --useragent [param] User-Agent to use for emulation of browser requests
</pre>
__Proper switch usage:__<br>

1. [Useragent](http://stream-recorder.com/forum/showpost.php?p=46905&postcount=101)<br>
2. [Grabbing the manifest url and auth parameters with firefox](http://stream-recorder.com/forum/showpost.php?p=46912&postcount=107)<br>
3. [Proxy](http://stream-recorder.com/forum/showpost.php?p=47056&postcount=107)<br>
4. [Play](http://stream-recorder.com/forum/showpost.php?p=50333&postcount=247)<br>

<center>__Installing PHP for dummies__</center>

1. Download [PHP 5.4](http://windows.php.net/downloads/releases/php-5.4.7-Win32-VC9-x86.zip) and extract it to __C:\PHP__ folder.<br>
2. Download [PHP.ini](http://www.mediafire.com/file/73pmlxqeuwdwdep/PHP.ini) and copy it to the same folder.<br>
3. Right click on &quot;My Computer&quot; and go to __Properties-&gt;Advanced-&gt;Environment Variables__ and add following string to the end of __Path__ Variable.
<pre><strong>;</strong>C:\PHP</pre>
4. Open cmd prompt and type __php -v__. if you have done above steps correctly then you will see something like following.
<pre>
PHP 5.4.7 (cli) (built: Sep 12 2012 23:48:31)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
</pre>
