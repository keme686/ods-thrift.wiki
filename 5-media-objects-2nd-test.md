
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:388172,487944,652743|176130,234789,237733&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,890476&chxr=1,0,890476&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:553,591,711|52437,53374,71484&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,72195&chxr=1,0,72195&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                            28142  388172  176130  564302  53965   591
thrift                              27463  487944  234789  722733  72195   711
thrift-compact                      26973  652743  237732  890476  52990   553
</pre>