In addition to providing named error strings, Presto maps error codes onto integers for use with APIs like JDBC's `SQLException` that require an integer.

Each connector is allocated its own 16-bit range of error codes.

<table>
<tr><th>Connector</th><th>Error Code Range</th></tr>
<tr><td>Hive</td><td><tt>0x0100</tt></td></tr>
<tr><td>Base JDBC</td><td><tt>0x0101</tt></td></tr>
<tr><td>Decoder</td><td><tt>0x0102</tt></td></tr>
<tr><td>Kafka</td><td><tt>0x0103</tt></td></tr>
<tr><td>Raptor</td><td><tt>0x0104</tt></td></tr>
</table>
