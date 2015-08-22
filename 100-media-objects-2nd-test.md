
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:8563639,24615064,56957213|4076193,5853871,5080350&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,62037563&chxr=1,0,62037563&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:6541,7266,8888|1053259,1072034,1435012&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1443900&chxr=1,0,1443900&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           675771 8563639 4076192 12639832 1079300  7266
thrift                             592217 24615064 5853871 30468935 1443900  8888
thrift-compact                     602046 56957213 5080350 62037563 1059800  6541
</pre>
