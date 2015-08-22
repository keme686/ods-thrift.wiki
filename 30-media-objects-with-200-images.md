<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:3268388,3426537,7909214|1173313,1474851,1264996&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,9174210&chxr=1,0,9174210&chxt=y,x&chxl=0:|thrift|thrift-compact|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:2148,2364,2876|315792,321426,430294&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,433170&chxr=1,0,433170&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           172258 3268388 1173313 4441701 323790  2364
thrift-compact                     209355 3426537 1474851 4901388 317940  2148
thrift                             231386 7909214 1264997 9174210 433170  2876
</pre>