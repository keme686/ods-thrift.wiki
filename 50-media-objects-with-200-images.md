
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:4790904,6098472,7422286|2095046,2161176,2156191&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,9578477&chxr=1,0,9578477&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:3410,3769,4596|526490,535881,717354&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,721950&chxr=1,0,721950&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           294271 4790904 2095045 6885950 539650  3769
thrift                             382217 6098472 2161175 8259648 721950  4596
thrift-compact                     306059 7422286 2156191 9578477 529900  3410
</pre>
