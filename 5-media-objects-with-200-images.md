
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:165104,280229,279988|78983,100916,112259&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,392247&chxr=1,0,392247&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:347,362,433|20849,21224,28445&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,28878&chxr=1,0,28878&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total(ms)   size  +dfl
protobuf                            10930  165104   78983 0.244087  21586   362
thrift                              11025  280229  100916 0.381145  28878   433
thrift-compact                      10820  279988  112259 0.392247  21196   347
</pre>