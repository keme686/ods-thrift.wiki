
<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:9659981,10616967,57662222|4101005,5758422,4865983&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,62528205&chxr=1,0,62528205&chxt=y,x&chxl=0:|thrift-compact|thrift|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:6541,7266,8888|1053259,1072034,1435012&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1443900&chxr=1,0,1443900&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                           609248 9659981 4101005 13760986 1079300  7266
thrift                             803705 10616967 5758422 16375389 1443900  8888
thrift-compact                     567533 57662222 4865983 62528205 1059800  6541
</pre>
