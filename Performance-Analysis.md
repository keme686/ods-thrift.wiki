After running the jvm-serialization benchmark on different data size, we find the following results:

Serialization time(ns)				
<pre>				
<b>File size(bytes)</b>	53884	134722	269452	538912	808372	1077832	1347292	2694592
Protobuf	        117608	388172	742724	1425519	3056821	4608606	5437026	8563639
Thrift-Compact	        164552	652743	1306838	4013397	5386534	5731235	9140247	56957213
Thrift-Binary	        206292	487944	1392833	1647645	2449888	5314774	6190356	24615064
</pre>