After running the jvm-serialization benchmark on different data size, we find the following results:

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