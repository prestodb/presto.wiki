In addition to providing named error strings, Presto maps error codes onto integers for use with APIs like JDBC's `SQLException` that require an integer.

Each connector is allocated its own 16-bit range of error codes, indicated in the table below. New allocations may be reserved by adding them to the table. In this document, a range such as `0x1234` represents `0x12340000` to `0x1234FFFF`.

The range `0x00FF` is reserved for use in clients (such as JDBC) to return client-side errors to applications. Error codes in this range will never be returned from the server.

Additionally, the range `0x7F00` to `0x7FFF` is reserved for private connectors. This is useful for connectors that are private to an organization (and thus will not conflict with other private connectors in other organizations).

<table>
<tr><th>Connector</th><th>Error Code Range</th></tr>
<tr><td>Hive</td><td><tt>0x0100</tt></td></tr>
<tr><td>Decoder</td><td><tt>0x0101</tt></td></tr>
<tr><td>Kafka</td><td><tt>0x0102</tt></td></tr>
<tr><td>Accumulo</td><td><tt>0x0103</tt></td></tr>
<tr><td>Cassandra</td><td><tt>0x0104</tt></td></tr>
<tr><td>ThriftConnector</td><td><tt>0x0105</tt></td></tr>
<tr><td>Raptor v1</td><td><tt>0x0300</tt></td></tr>
<tr><td>Raptor v2</td><td><tt>0x0301</tt></td></tr>
<tr><td>Base JDBC</td><td><tt>0x0400</tt></td></tr>
<tr><td>Atop</td><td><tt>0x0500</tt></td></tr>
<tr><td>Local File</td><td><tt>0x0501</tt></td></tr>
<tr><td>Memory</td><td><tt>0x0502</tt></td></tr>
<tr><td>Elasticsearch</td><td><tt>0x0503</tt></td></tr>
<tr><td>Pinot</td><td><tt>0x0505</tt></td></tr>
<tr><td>Druid</td><td><tt>0x0506</tt></td></tr>
<tr><td>Native Plan Checker</td><td><tt>0x0519</tt></td></tr>
<tr><td>Parquet</td><td><tt>0x0605</tt></td></tr>
</table>

The following code shows the recommended way for a connector to implement error codes. In this example, the connector is allocated range `0x1234`:

```java
public enum ExampleErrorCode
        implements ErrorCodeSupplier
{
    EXAMPLE_ERROR(0),
    ANOTHER_EXAMPLE_ERROR(1);

    private final ErrorCode errorCode;

    ExampleErrorCode(int code)
    {
        errorCode = new ErrorCode(code + 0x1234_0000, name());
    }

    @Override
    public ErrorCode toErrorCode()
    {
        return errorCode;
    }
}
