<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:2448799,3112676,3595039|1470342,1248801,1287862&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,4882901&chxr=1,0,4882901&chxt=y,x&chxl=0:|thrift-compact|protobuf|thrift'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:2148,2364,2876|315792,321426,430294&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,433170&chxr=1,0,433170&chxt=y,x&chxl=0:|thrift|protobuf|thrift-compact'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
thrift                             170615 2448799 1470342 3919141 433170  2876
protobuf                           218035 3112676 1248802 4361477 323790  2364
thrift-compact                     171686 3595039 1287862 4882901 317940  2148
</pre>