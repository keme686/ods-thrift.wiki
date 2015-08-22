<h3>Test Platform</h3>
OS:Windows 8.1
JVM:Oracle Corporation 1.8.0_25
CPU:Intel64 Family 6 Model 69 Stepping 1, GenuineIntel os-arch:AMD64
Cores (incl HT):4

<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:169516,267747,273163|73439,90715,94591&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,367754&chxr=1,0,367754&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:767,766,911|15116,15206,22498&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,23409&chxr=1,0,23409&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            11499  169516   73439  242955  15883   767
thrift-compact                      11037  267747   90715  358462  15972   766
thrift                              11256  273163   94590  367754  23409   911
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            11499  169516   73439  242955  15883   767
thrift-compact                      11037  267747   90715  358462  15972   766
thrift                              11256  273163   94590  367754  23409   911
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>
