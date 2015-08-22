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
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:17496,18473,19518|10260,12040,11448&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,30966&chxr=1,0,30966&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:654,639,717|1544,1571,2518&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,3235&chxr=1,0,3235&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                             1484   17496   10260   27756   2198   654
thrift-compact                       1518   18473   12040   30513   2210   639
thrift                               1412   19518   11449   30966   3235   717
</pre>


<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                             1484   17496   10260   27756   2198   654
thrift-compact                       1518   18473   12040   30513   2210   639
thrift                               1412   19518   11449   30966   3235   717
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>

