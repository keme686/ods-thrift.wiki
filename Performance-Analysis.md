After running the jvm-serialization benchmark on different data size, we find the following results:

<h3>File sizes (bytes)</h3>
The data file to be serialized/deserialized is a <i>Media</i> object with 200 images as shown [here.](https://github.com/keme686/ods-thrift/wiki)
<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Media object</td><td>2</td><td> 5</td><td> 10</td><td> 20</td><td> 30</td><td> 40</td><td> 50</td><td> 100</td>
</tr>
</table>

<h3>Serialization time(ns)</h3>
<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Protobuf</td><td>117608</td><td>388172</td><td>742724</td><td>1425519</td><td>3056821</td><td>4608606</td><td>	5437026</td><td>8563639</td>
</tr>
<tr>
<td>Thrift-Compact</td><td>164552</td><td>652743</td><td>1306838</td><td>4013397</td><td>5386534</td><td>5731235	</td><td>9140247</td><td>56957213</td>
</tr>
<tr>
<td>Thrift-Binary</td><td>206292</td><td>487944</td><td>1392833</td><td>1647645</td><td>2449888</td><td>5314774</td><td>6190356</td><td>24615064</td>
</tr>
</table>

![Serialization time](https://github.com/keme686/ods-thrift/blob/master/Analysis/ser%20time.png)

<h3>Deserialization time(ns)</h3>

<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Protobuf</td><td>74387</td><td>176130</td><td>369210</td><td>761074</td><td>1131773</td><td>1400920</td><td>2080399</td><td>4076192</td>
</tr>
<tr>
<td>Thrift-Compact</td><td>94563</td><td>237732</td><td>479949</td><td>943715</td><td>1427422</td><td>2029230</td><td>2525463</td><td>5080350</td>
</tr>
<tr>
<td>Thrift-Binary</td><td>93352</td><td>234789</td><td>469017</td><td>838806</td><td>1274466</td><td>2251665</td><td>2741299</td><td>5853871</td>
</tr>
</table>

![Deserialization time (ns)](https://github.com/keme686/ods-thrift/blob/master/Analysis/Deser%20time.png)

<h3>Total time(ns)- Serialization + Deserialization time </h3>
<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Protobuf</td><td>191996</td><td>564302</td><td>1111934</td><td>2186593</td><td>4188594</td><td>6009526</td><td>7517425</td><td>12639832</td>
</tr>
<tr>
<td>Thrift-Compact</td><td>259115</td><td>890476</td><td>1786787</td><td>4957112</td><td>6813956</td><td>7760465</td><td>11665710</td><td>62037563</td>
</tr>
<tr>
<td>Thrift-Binary</td><td>299643</td><td>722733</td><td>1861850</td><td>2486451</td><td>3724354</td><td>7566439</td><td>8931655</td><td>30468935</td>
</tr>
</table>

![Total time (ns)](https://github.com/keme686/ods-thrift/blob/master/Analysis/Total%20time.png)

<h3>Size on wire (bytes)</h3>
<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Protobuf</td><td>21586</td><td>53965</td><td>107930</td><td>215860</td><td>323790</td><td>431720</td><td>539650</td><td>1079300</td>
</tr>
<tr>
<td>Thrift-Compact</td><td>21196</td><td>52990</td><td>105980</td><td>211960</td><td>317940</td><td>423920</td><td>529900</td><td>1059800</td>
</tr>
<tr>
<td>Thrift-Binary</td><td>28878</td><td>72195</td><td>144390</td><td>288780</td><td>433170</td><td>577560</td><td>721950</td><td>1443900</td>
</tr>
</table>
![Size on wire (bytes)](https://github.com/keme686/ods-thrift/blob/master/Analysis/data%20size%20on%20wire.png)

<h3>Deflate compression size (bytes)</h3>
<table><tr>				
<th>File size(bytes)</th><th>53884</th><th>134722</th><th>269452</th><th>538912</th><th>808372</th><th>1077832</th><th>1347292</th><th>2694592</th>
</tr>
<tr>
<td>Protobuf</td><td>362</td><td>591</td><td>952</td><td>1662</td><td>2364</td><td>3069</td><td>3769</td><td>7266</td>
</tr>
<tr>
<td>Thrift-Compact</td><td>347</td><td>553</td><td>874</td><td>1511</td><td>2148</td><td>2778</td><td>3410</td><td>6541</td>
</tr>
<tr>
<td>Thrift-Binary</td><td>433</td><td>711</td><td>1151</td><td>2015</td><td>2876</td><td>3736</td><td>4596</td><td>8888</td>
</tr>
</table>
![DEFLATE compression size (bytes)](https://github.com/keme686/ods-thrift/blob/master/Analysis/Compressed%20size.png)