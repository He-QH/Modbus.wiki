```
  class Modbus
    {
        /// <summary>
        /// 读取模式
        /// </summary>
        public enum ReadType
        {
            //功能码01
            Read01 = 0x01,//读线圈
            //功能码02
            Read02 = 0x02,//读离散输入
            //功能码03
            Read03 = 0x03,//读保持型寄存器
            //功能码04
            Read04 = 0x04//	读输入寄存器
        }
        /// <summary>
        /// 写入模式
        /// </summary>
        public enum WriteType
        {
            //功能码05
            Write01 = 0x05,//写单个线圈
            //功能码06
            Write03 = 0x06,//写单个寄存器
            //功能码0F
            Write01s = 0x0F,//写多个线圈
            //功能码10
            Write03s = 0x10//写多个寄存器
        }
/// <summary>
/// 数据类型枚举
/// </summary>
public enum DataType
{
	ByteArray,  // byte[]
	Bool,       // bool
	Int16,      // short
	UInt16,     // ushort
	Int32,      // int
	UInt32,     // uint
	Float,      // float
	Double,     // double
	Int64,      // long
	UInt64,     // ulong
	HexString   // 16进制字符串
}
        public static byte[] CRC16(byte[] data)
        {
            int len = data.Length;
            if (len > 0)
            {
                ushort crc = 0xFFFF;

                for (int i = 0; i < len; i++)
                {
                    crc = (ushort)(crc ^ (data[i]));
                    for (int j = 0; j < 8; j++)
                    {
                        crc = (crc & 1) != 0 ? (ushort)((crc >> 1) ^ 0xA001) : (ushort)(crc >> 1);
                    }
                }
                byte hi = (byte)((crc & 0xFF00) >> 8); //高位置
                byte lo = (byte)(crc & 0x00FF); //低位置

                return BitConverter.IsLittleEndian ? new byte[] { lo, hi } : new byte[] { hi, lo };
            }
            return new byte[] { 0, 0 };
        }
        /// <summary>
        /// 获取读取数据请求报文
        /// </summary>
        /// <param name="slaveStation">从站地址</param>
        /// <param name="readType">读取模式</param>
        /// <param name="startAdr">起始地址</param>
        /// <param name="length">读取长度</param>
        /// <returns></returns>
        public static byte[] RTUBuildReadRequest(int slaveStation, ReadType readType, short startAdr, short length)
        {
            //站地址	功能码	起始地址（高位）	起始地址（低位）	读取数量（高位）	读取数量（低位）	CRC16校验码
            //1字节     1字节   1字节                 1字节             1字节                 1字节             2字节
            //定义临时字节列表
            List<byte> temp = new List<byte>();

            //依次放入头两位字节（站地址和读取模式）
            temp.Add((byte)slaveStation);
            temp.Add((byte)readType);

            //获取起始地址及读取长度
            byte[] start = BitConverter.GetBytes(startAdr);
            byte[] count = BitConverter.GetBytes(length);

            //判断系统是否为小端存储
            //如果为true，BitConverter.GetBytes方法会返回低字节在前，高字节在后的字节数组，
            //而ModbusRTU则需要高字节在前，低字节在后，所以需要做一次反转操作。
            if (BitConverter.IsLittleEndian)
            {
                Array.Reverse(start);
                Array.Reverse(count);
            }

            //依次放入起始地址和读取长度
            temp.AddRange(start);
            temp.AddRange(count);

            //获取校验码并在最后放入
            temp.AddRange(CRC16(temp.ToArray()));

            return temp.ToArray();
        }

        public static bool RTUParseReadResponse(byte[] response, out byte[] data)
        {
            //站地址	功能码	数据字节数	数据	CRC16校验码
            //1字节     1字节   1字节       N字节   2字节
                        data = null;
            if (response == null || response.Length < 5) // 至少需要从站地址、功能码、字节数、CRC2字节
                return false;

            // 检查CRC
            int crcOffset = response.Length - 2;
            byte[] receivedCrc = new byte[2] { response[crcOffset], response[crcOffset + 1] };
            byte[] calculatedCrc = CRC16(response.Take(crcOffset).ToArray());

            if (!receivedCrc.SequenceEqual(calculatedCrc))
                return false;

            // 验证从站地址和功能码匹配
            byte slaveAddress = response[0];
            byte functionCode = response[1];

            // 这里可以加入额外的验证逻辑，比如检查从站地址和功能码是否符合预期

            // 获取数据长度
            byte byteCount = response[2];

            // 检查剩余的数据长度是否与byteCount一致
            if (response.Length != 3 + byteCount + 2) // 加2是因为还有CRC
                return false;

            // 提取实际的数据部分
            data = response.Skip(3).Take(byteCount).ToArray();

            return true;
        }

        /// <summary>
        /// 获取写入数据请求报文
        /// </summary>
        /// <param name="slaveStation">从站地址</param>
        /// <param name="writeType">写入模式</param>
        /// <param name="startAdr">起始地址</param>
        /// <param name="value">要写入的值</param>
        /// <returns></returns>
        public static byte[] RTUBuildWriteRequest(int slaveStation, WriteType writeType, short startAdr, short value)
        {
            //站地址   功能码     寄存器地址高位     寄存器地址低位     写入值高位       写入值低位       CRC
            //1字节    1字节      1字节              1字节              1字节             1字节           2字节       

            //从站响应报文和请求报文相同，可以直接用返回值验证

            if (writeType != WriteType.Write03 && writeType != WriteType.Write01)
                throw new ArgumentException("Invalid write type for this method.");
            List<byte> temp = new List<byte>();

            // 放入站地址和写入模式
            temp.Add((byte)slaveStation);
            temp.Add((byte)writeType);

            // 获取起始地址及写入值（start、val是两个字节）
            byte[] start = BitConverter.GetBytes(startAdr);
            byte[] val = BitConverter.GetBytes(value);

            if (BitConverter.IsLittleEndian)
            {
                Array.Reverse(start);
                Array.Reverse(val);
            }

            // 依次放入起始地址和写入值
            temp.AddRange(start);
            temp.AddRange(val);

            // 获取校验码并在最后放入
            temp.AddRange(CRC16(temp.ToArray()));

            return temp.ToArray();
        }
        
        /// <summary>
        ///  获取写入多个数据请求报文
        /// </summary>
        /// <param name="slaveStation">从站地址</param>
        /// <param name="writeType">写入模式</param>
        /// <param name="startAdr">起始地址</param>
        /// <param name="values">要写入的值数组</param>
        /// <param name="response">从站预期返回报文，用于校验</param>
        /// <returns></returns>
        public static byte[] RTUBuildWriteMultipleRequest(int slaveStation, WriteType writeType, short startAdr, short[] values, out byte[] response)
        {
            //请求报文
            //站地址   功能码     起始地址高位     起始地址低位     写入数量高位       写入数量低位      字节数       写入值        CRC
            //1字节    1字节      1字节              1字节              1字节             1字节           1字节       N字节         2字节

            //响应报文
            //站地址   功能码     起始地址（高位）	起始地址（低位）	写入数量（高位）	写入数量（低位）	CRC16校验码
            //1字节    1字节      1字节             1字节               1字节                 1字节             2字节
            if (writeType != WriteType.Write03s && writeType != WriteType.Write01s)
                throw new ArgumentException("Invalid write type for this method.");

            List<byte> temp = new List<byte>();

            // 添加从站地址和功能码
            temp.Add((byte)slaveStation);
            temp.Add((byte)writeType);

            // 将起始地址转换为大端字节序并添加到列表中
            byte[] start = BitConverter.GetBytes(startAdr);
            if (BitConverter.IsLittleEndian)
            {
                Array.Reverse(start);
            }
            temp.AddRange(start);

            // 计算要写的寄存器或线圈的数量
            short quantity = 0;
            if (writeType == WriteType.Write03s)
            {
                // 对于写多个寄存器，每个寄存器占用2个字节
                quantity = (short)values.Length;
                // 每个寄存器值占用2个字节
                byte byteCount = (byte)(quantity * 2);
                temp.Add(byteCount); // 字节数

                foreach (short value in values)
                {
                    byte[] val = BitConverter.GetBytes(value);
                    if (BitConverter.IsLittleEndian)
                    {
                        Array.Reverse(val);
                    }
                    temp.AddRange(val);
                }
            }
            else if (writeType == WriteType.Write01s)
            {
                // 对于写多个线圈，每个线圈由一个位表示
                quantity = (short)values.Length;
                // 计算表示所有线圈所需的字节数
                int byteCount = (int)Math.Ceiling(quantity / 8.0);
                temp.Add((byte)byteCount); // Byte count

                // 将短整型数组转换为布尔数组，再转换为字节数组
                bool[] bools = values.Select(v => v != 0).ToArray();
                BitArray bits = new BitArray(bools);
                byte[] bytes = new byte[byteCount];
                bits.CopyTo(bytes, 0);
                temp.AddRange(bytes);
            }

            // 添加要写的寄存器/线圈的数量
            byte[] qty = BitConverter.GetBytes(quantity);
            if (BitConverter.IsLittleEndian)
            {
                Array.Reverse(qty);
            }
            temp.InsertRange(4, qty); // 插入到起始地址之后的位置

            List<byte> responseTemp = temp.GetRange(0, 6);
            responseTemp.AddRange(CRC16(responseTemp.ToArray()));
            response = responseTemp.ToArray();//用于校验从站返回的报文

            temp.AddRange(CRC16(temp.ToArray()));

            return temp.ToArray();
        }



        //Modbus TCP报文比TRU多了一个7字节的MBAP头。
        //ModbusTCP协议一般用于TCP或UDP通信，而TCF和UDP本身就具备数据校验，因此不需要再加CRC校验了
        //事务处理标识符可以理解为报文的编号，服务器会复制客户端 的事务处理标识符进行响应，因此事务处理标识符并没有实际意义，一般情况下我们会使用ID自增的方式，
        //协议标识符（Protocol Identifier）：对于 Modbus TCP，这个值始终为 0x0000
        //长度:长度表示它后面有多少个字节，即单元标识符、功能码、数据这三个部分 的字节个数，长度占用2个字节长度。
        //单元标识符类似从站地址，用于区分同一网络上的多个Modbus设备
        //事务    协议	    长度	单元标识符	    功能码	   
        //2字节   2字节     2字节     1字节         1字节

        // 协议标识符：对于标准的Modbus TCP，这个值固定为0x0000，表示使用的是Modbus协议。
        private const ushort ProtocolIdentifier = 0x0000;

        // 事务处理标识符
        private static ushort transactionId = 0;

        /// <summary>
        /// 构建TCP读取请求报文
        /// </summary>
        /// <param name="unitIdentifier">单元标识符（从站地址）</param>
        /// <param name="readType">读取模式</param>
        /// <param name="startAdr">起始地址</param>
        /// <param name="length">读取长度</param>
        /// <returns></returns>
        public static byte[] TCPBuildReadRequest(int unitIdentifier, ReadType readType, short startAdr, short length)
        {
            byte[] rtuRequest = Modbus.RTUBuildReadRequest(unitIdentifier, readType, startAdr, length);
            return BuildTCPFrame(rtuRequest.Take(rtuRequest.Length - 2).ToArray());//长度减2，去除CRC校验码
        }
        /// <summary>
        /// 解析TCP读取命令的返回值。
        /// </summary>
        /// <param name="response">从服务器接收到的字节数组</param>
        /// <returns>包含读取到的数据的字节数组。</returns>
        public static byte[] TCPParseReadResponse(byte[] response)
        {
            // 检查响应长度是否至少为MBAP头的长度（6字节）
            if (response.Length < 6)
                throw new ArgumentException("响应信息太短，无法成为有效的Modbus TCP响应。");

            // 检查事务处理标识符、协议标识符以及长度字段
            ushort transactionId = BitConverter.ToUInt16(response, 0);
            ushort protocolId = BitConverter.ToUInt16(response, 2);
            ushort length = BitConverter.ToUInt16(response, 4);

            // 验证协议标识符是否为0x0000，表示使用的是Modbus协议
            if (protocolId != ProtocolIdentifier)
                throw new ArgumentException("响应中的协议标识符无效。");

            // 检查剩余的字节数是否与长度字段相匹配
            if (response.Length != 6 + length)
                throw new ArgumentException("长度字段与实际响应长度不匹配。");

            // 提取单元标识符（Unit Identifier），通常为1个字节
            byte unitIdentifier = response[6];
           
            // 检查功能码以确保是预期的读取响应之一
            if (!Enum.IsDefined(typeof(ReadType), response[7]))
            {
                // 如果功能码不在 ReadType 枚举中，则抛出异常
                throw new ArgumentException($"响应中包含意外的功能码: {response[7]}。");
            }

            // 提取数据部分，跳过MBAP头（6字节）和单元标识符（1字节）以及功能码（1字节）
            byte[] data = response.Skip(8).ToArray();

            return data;
        }


        /// <summary>
        /// 构建TCP写入请求报文
        /// </summary>

        /// <summary>
        /// 构建TCP写入多个请求报文
        /// </summary>
        /// <param name="unitIdentifier">单元标识符（从站地址）</param>
        /// <param name="writeType">写入模式</param>
        /// <param name="startAdr">起始地址</param>
        /// <param name="values">要写入的值数组</param>
        /// <param name="response">从站预期返回报文，用于校验</param>
        /// <returns></returns>
        public static byte[] TCPBuildWriteMultipleRequest(int unitIdentifier, WriteType writeType, short startAdr, short[] values, out byte[] response)
        {
            byte[] rtuRequest = Modbus.RTUBuildWriteMultipleRequest(unitIdentifier, writeType, startAdr, values, out byte[] rtuResponse);

           
            response = BuildTCPFrame(rtuResponse.Take(rtuResponse.Length - 2).ToArray());//用于校验从站返回的报文

            return BuildTCPFrame(rtuRequest.Take(rtuRequest.Length - 2).ToArray());//长度减2，去除CRC校验码
        }

        /// <summary>
        /// 构建完整的TCP帧，包括MBAP头和应用数据单元（ADU），其中ADU中不包含单元标识符
        /// </summary>
        private static byte[] BuildTCPFrame(byte[] pdu)
        {
            if (transactionId==ushort.MaxValue)
            {
                transactionId = 0;
            }
            byte[] mbapHeader = new byte[6];

            // 将事务处理标识符转换为字节数组并复制到MBAP头部的前两个字节
            BitConverter.GetBytes(++transactionId).CopyTo(mbapHeader, 0);

            // 固定协议标识符为0x0000，并将其复制到MBAP头部的第三个和第四个字节
            BitConverter.GetBytes(ProtocolIdentifier).CopyTo(mbapHeader, 2);

            // 计算长度字段，它表示随后的字节数，即单元标识符、功能码、数据这三部分的总字节数
            byte[] lengthBytes = BitConverter.GetBytes((ushort)(pdu.Length)); // PDU是RTU方法返回的，本身就是从站地址+功能码+数据，所以不需要减1
            if (BitConverter.IsLittleEndian) Array.Reverse(lengthBytes); // 确保大端序
            lengthBytes.CopyTo(mbapHeader, 4);

            

            // 创建一个列表来组合MBAP头部和PDU
            List<byte> tcpFrame = new List<byte>();
            tcpFrame.AddRange(mbapHeader);
            tcpFrame.AddRange(pdu);

            // 返回组合后的TCP帧作为字节数组
            return tcpFrame.ToArray();
        }
    }
```