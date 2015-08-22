<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:986548,13403188,14108947|385982,482745,504960&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,14613907&chxr=1,0,14613907&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:874,952,1151|105106,106978,143239&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,144390&chxr=1,0,144390&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            53879  986548  385982 1372530 107930   952
thrift-compact                      66609 13403188  482745 13885933 105980   874
thrift                              57682 14108947  504960 14613907 144390  1151
</pre>
