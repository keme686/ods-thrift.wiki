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
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1731559,3766409,4880411|343643,397605,380719&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,5261130&chxr=1,0,5261130&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1322,1239,1712|71698,72231,106048&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,107760&chxr=1,0,107760&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            54044 1731559  343643 2075202  73020  1322
thrift-compact                      50534 3766409  397604 4164014  73470  1239
thrift                              53239 4880411  380719 5261130 107760  1712
</pre>


<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            54044 1731559  343643 2075202  73020  1322
thrift-compact                      50534 3766409  397604 4164014  73470  1239
thrift                              53239 4880411  380719 5261130 107760  1712
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>
