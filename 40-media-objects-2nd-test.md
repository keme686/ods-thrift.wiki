
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:4608606,5314774,5731235|1400920,2251665,2029230&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,7760465&chxr=1,0,7760465&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:2778,3069,3736|421142,428651,573824&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,577560&chxr=1,0,577560&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           227761 4608606 1400920 6009526 431720  3069
thrift                             216703 5314774 2251665 7566439 577560  3736
thrift-compact                     259791 5731235 2029230 7760465 423920  2778
</pre>
