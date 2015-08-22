<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:4506019,5769391,6931513|2181807,2149591,2353714&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,9285227&chxr=1,0,9285227&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:3410,3769,4596|526490,535881,717354&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,721950&chxr=1,0,721950&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
thrift-compact                     312187 4506019 2181807 6687826 529900  3410
protobuf                           302633 5769391 2149591 7918982 539650  3769
thrift                             286986 6931513 2353714 9285227 721950  4596
</pre>