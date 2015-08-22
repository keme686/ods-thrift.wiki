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
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:200749,198973,251845|113222,130620,144292&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,396137&chxr=1,0,396137&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:889,855,1064|23451,23635,34856&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,35920&chxr=1,0,35920&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            19914  200749  113223  313971  24340   889
thrift-compact                      16961  198973  130620  329593  24490   855
thrift                              16905  251845  144291  396137  35920  1064
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            16673  211882  113184  325066  24340   889
thrift-compact                      17105  204120  133470  337590  24490   855
thrift                              17315  224136  133656  357792  35920  1064
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>

