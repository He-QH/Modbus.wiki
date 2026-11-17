在Socket中使用modbus时，发送和接受数据写在同一个方法里，加锁。
```
public class ModbusTcpClient
{
    private readonly SemaphoreSlim _semaphore = new(1, 1);

    public async Task<byte[]> ReadAsync(
        ushort address,
        ushort length)
    {
        byte[] request = Modbus.TCPBuildReadRequest(
            1, Modbus.ReadType.Read03, address, length);

        byte[] response = await SendRequestAsync(request);

        return Modbus.TCPParseReadResponse(response);
    }

    public async Task WriteAsync(
        ushort address,
        short value)
    {
        byte[] request = Modbus.TCPBuildWriteRequest(
            1, Modbus.WriteType.Write03, address, value);

        await SendRequestAsync(request);
    }

    private async Task<byte[]> SendRequestAsync(byte[] request)
    {
        await _semaphore.WaitAsync();

        try
        {
            // 发送请求
            // 接收完整响应
            // 返回响应
        }
        finally
        {
            _semaphore.Release();
        }
    }
}
```