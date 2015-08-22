<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1625581,13594133,24627436|768325,860260,999053&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,25626489&chxr=1,0,25626489&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1511,1662,2015|210449,214198,286765&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,288780&chxr=1,0,288780&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           118658 1625581  768325 2393906 215860  1662
thrift-compact                     109591 13594133  860261 14454393 211960  1511
thrift                             117986 24627436  999053 25626489 288780  2015
</pre>