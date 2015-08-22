
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:5437026,6190356,9140247|2080399,2741299,2525463&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,11665710&chxr=1,0,11665710&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:3410,3769,4596|526490,535881,717354&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,721950&chxr=1,0,721950&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           285669 5437026 2080399 7517425 539650  3769
thrift                             258294 6190356 2741299 8931655 721950  4596
thrift-compact                     289523 9140247 2525463 11665710 529900  3410
</pre>
