
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1425519,1647645,4013397|761074,838806,943715&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,4957112&chxr=1,0,4957112&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1511,1662,2015|210449,214198,286765&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,288780&chxr=1,0,288780&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           108591 1425519  761074 2186593 215860  1662
thrift                             108908 1647645  838806 2486451 288780  2015
thrift-compact                     109331 4013397  943715 4957112 211960  1511
</pre>
