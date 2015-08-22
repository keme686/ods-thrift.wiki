
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1474469,1940524,4330359|957618,774311,958456&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,5288815&chxr=1,0,5288815&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:1511,1662,2015|210449,214198,286765&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,288780&chxr=1,0,288780&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
thrift-compact                     107372 1474469  957617 2432087 211960  1511
protobuf                           106066 1940524  774311 2714835 215860  1662
thrift                             111857 4330359  958457 5288815 288780  2015
</pre>