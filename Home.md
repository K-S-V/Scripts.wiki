<p>AdobeHDS is a php script to join HDS fragments into flv file. you can either use <strong>manifest</strong> switch or use any download manager with batch capabilities to download the fragments. f4f extension is optional.</p>
<p>if you fragments are serially numbered without a base filename (1.f4f, 2.f4f.......99.f4f) then you can run the script without any parameter and it will look for the fragments in current directory and output will be saved as Joined.flv.</p>
<p>However if your fragments are named with base filename (MyVideo-Seg1-Frag1.f4f, MyVideo-Seg1-Frag2.f4f.........MyVideo-Seg1-Frag99.f4f) then you can pass the base filename with <strong>fragments</strong> parameter to the script and it will look for the fragments starting with this name and output will be saved as MyVideo-Seg1-Frag.flv.</p>
<p>Usage:</p>
<pre>
php AdobeHDS.php --manifest <strong>&quot;your_manifest_url&quot;</strong> --delete</pre>
<p>1.f4f, 2.f4f.......99.f4f</p>
<pre>php AdobeHDS.php</pre>
<p>MyVideo-Seg1-Frag1.f4f, MyVideo-Seg1-Frag2.f4f.........MyVideo-Seg1-Frag99.f4f</p>
<pre>
php AdobeHDS.php MyVideo-Seg1-Frag
</pre>
<p>You can use script with following switches:</p>
<pre>
 --help              displays this help
 --debug             show debug output
 --delete            delete fragments after processing
 --fproxy            force proxy for downloading of fragments
 --play              dump flv data to stderr for piping to another program
 --rename            rename fragments sequentially before processing
 --auth      [param] authentication string for fragment requests
 --duration  [param] stop live recording after specified number of seconds
 --filesize  [param] split output file in chunks of specified size (MB)
 --fragments [param] base filename for fragments
 --manifest  [param] manifest file for downloading of fragments
 --outdir    [param] destination folder for output file
 --parallel  [param] number of fragments to download simultaneously
 --proxy     [param] proxy for downloading of manifest
 --quality   [param] selected quality level (low|medium|high) or exact bitrate
 --start     [param] start from specified fragment
 --useragent [param] User-Agent to use for emulation of browser requests
</pre>
<p><strong>Proper switch usage:</strong></p>
<p>
1. <a href=http://stream-recorder.com/forum/showpost.php?p=46905&postcount=101>Useragent</a><br />
2. <a href=http://stream-recorder.com/forum/showpost.php?p=46912&postcount=107>Grabbing the manifest url and auth parameters with firefox</a><br />
3. <a href=http://stream-recorder.com/forum/showpost.php?p=47056&postcount=107>Proxy</a><br />
4. <a href=http://stream-recorder.com/forum/showpost.php?p=50333&postcount=247>Play</a></p>

<center><strong>Installing PHP for dummies</strong></center>
<p>
1. Download <a href=http://windows.php.net/downloads/releases/php-5.4.4-Win32-VC9-x86.zip>PHP 5.4</a> and extract it to C:\PHP folder.<br />
2. Download <a href=http://www.mediafire.com/file/yu86i2l12eae9m9/PHP.ini>PHP.ini</a> and copy it to the same folder.<br />
3. Right click on &quot;My Computer&quot; and go to Properties-&gt;Advanced-&gt;Environment Variables and add following string to the end of <strong>Path </strong>Variable.</p>
<pre>
<span style="color:#ff0000;">;</span>C:\PHP</pre>
<p>4. Open cmd prompt and type <strong>php -v</strong>. if you have done above steps correctly then you will see something like following.</p>
<pre>
PHP 5.4.5 (cli) (built: Jul 18 2012 22:31:03)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
</pre>
