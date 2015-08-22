
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:117608,164552,206292|74388,94563,93351&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,299643&chxr=1,0,299643&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:347,362,433|20849,21224,28445&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,28878&chxr=1,0,28878&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            10921  117608   74387  191996  21586   362
thrift-compact                      11156  164552   94563  259115  21196   347
thrift                              10524  206292   93352  299643  28878   433
</pre>
