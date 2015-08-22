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
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:15160967,20756650,24535664|561179,530097,505256&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,25040920&chxr=1,0,25040920&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1527,1418,2022|95833,96542,141658&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,143680&chxr=1,0,143680&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            75197 15160967  561180 15722146  97360  1527
thrift-compact                      68225 20756650  530097 21286747  97960  1418
thrift                              67257 24535664  505256 25040920 143680  2022
</pre>


<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            75197 15160967  561180 15722146  97360  1527
thrift-compact                      68225 20756650  530097 21286747  97960  1418
thrift                              67257 24535664  505256 25040920 143680  2022
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>