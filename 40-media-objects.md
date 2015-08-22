<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:4860731,5679955,7810461|1706969,1758623,2546679&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,10357140&chxr=1,0,10357140&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:2778,3069,3736|421142,428651,573824&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,577560&chxr=1,0,577560&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           247983 4860731 1706969 6567700 431720  3069
thrift                             309048 5679955 1758623 7438578 577560  3736
thrift-compact                     227998 7810461 2546679 10357140 423920  2778
</pre>
