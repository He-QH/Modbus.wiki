class Modbus
{
	//Big-endian：高位字节存入低地址，低位字节存入高地址
	//Little-endian：低位字节存入低地址，高位字节存入高地址

	//在 写单个线圈（功能码 0x05） 时，0xFF00 表示 ON，0x0000 表示 OFF
	//在 读单个线圈 时，ON 通常返回 0xFF（或 0x01），OFF 返回 0x00。

	//一个寄存器是一个字，双字是两个寄存器
	//写入多个线圈，写入数量是2，传入字节00000111，只改变把只有 startAdr 和 startAdr + 1 这两个线圈会被修改1，不会把8个位的状态都改变

	/// <summary>
	/// 读取模式
	/// </summary>
	public enum ReadType
	{
		//功能码01
		Read01 = 0x01,//读线圈  可读可写            返回一个字节
					  //功能码02
		Read02 = 0x02,//读离散输入  只读        返回一个字节                   
					  //功能码03
		Read03 = 0x03,//读保持型寄存器 可读可写    返回一个字
					  //功能码04
		Read04 = 0x04//	读输入寄存器 只读      返回一个字  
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
	/// <param name="length">读取长度（一个寄存器一个字，如果读双字，读取长度需要*2）</param>
	/// <returns></returns>
	public static byte[] RTUBuildReadRequest(int slaveStation, ReadType readType, ushort startAdr, ushort length)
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
	/// <summary>
	/// 根据读取请求返回报文解析数据字节
	/// </summary>
	/// <param name="response"></param>
	/// <param name="value"></param>
	/// <returns></returns>
	public static bool RTUParseReadResponse(byte[] response, out byte[] value)
	{
		//站地址	功能码	数据字节数	数据	CRC16校验码
		//1字节     1字节   1字节       N字节   2字节
		value = null;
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
		value = response.Skip(3).Take(byteCount).ToArray();

		return true;
	}

	/// <summary>
	/// 根据数据字节解析值
	/// </summary>
	/// <typeparam name="T"></typeparam>
	/// <param name="response"></param>
	/// <param name="result"></param>
	/// <param name="dataType"></param>
	/// <returns></returns>
	public static bool RTUParseReadResponse<T>(byte[] response, out T result, DataType dataType)
	{
		result = default(T);
		if (!RTUParseReadResponse(response, out byte[] data))
		{
			return false; // CRC 或格式错误
		}
		if (BitConverter.IsLittleEndian && data.Length > 1)
		{
			if (dataType == DataType.Int32 || dataType == DataType.UInt32 || dataType == DataType.Float)
			{
				if (data.Length >= 4)
				{
					byte[] swappedData = new byte[data.Length];
					Buffer.BlockCopy(data, 2, swappedData, 0, 2);
					Buffer.BlockCopy(data, 0, swappedData, 2, 2);
					data = swappedData;
				}
				Array.Reverse(data);
			}
			else if (dataType == DataType.Double || dataType == DataType.Int64 || dataType == DataType.UInt64)
			{
				if (data.Length >= 8)
				{
					byte[] swappedData = new byte[data.Length];
					Buffer.BlockCopy(data, 4, swappedData, 0, 4);
					Buffer.BlockCopy(data, 0, swappedData, 4, 4);
					data = swappedData;
				}
				Array.Reverse(data);
			}

			else if (dataType == DataType.Int16 || dataType == DataType.UInt16)
			{
				// 对于16位数据，直接反转整个数组
				Array.Reverse(data);
			}
		}

		switch (dataType)
		{
			case DataType.Bool when data.Length >= 1:
				result = (T)(object)(data[0] != 0);
				break;

			case DataType.Int16 when data.Length >= 2:
				result = (T)(object)BitConverter.ToInt16(data, 0);
				break;

			case DataType.UInt16 when data.Length >= 2:
				result = (T)(object)BitConverter.ToUInt16(data, 0);
				break;

			case DataType.Int32 when data.Length >= 4:
				result = (T)(object)BitConverter.ToInt32(data, 0);
				break;

			case DataType.UInt32 when data.Length >= 4:
				result = (T)(object)BitConverter.ToUInt32(data, 0);
				break;

			case DataType.Float when data.Length >= 4:
				result = (T)(object)BitConverter.ToSingle(data, 0);
				break;

			case DataType.Double when data.Length >= 8:
				result = (T)(object)BitConverter.ToDouble(data, 0);
				break;

			case DataType.Int64 when data.Length >= 8:
				result = (T)(object)BitConverter.ToInt64(data, 0);
				break;

			case DataType.UInt64 when data.Length >= 8:
				result = (T)(object)BitConverter.ToUInt64(data, 0);
				break;

			case DataType.ByteArray:
				result = (T)(object)data;
				break;
			case DataType.HexString:
				// 将字节数组转换为16进制字符串
				/*A1B2*/
				result = (T)(object)BitConverter.ToString(data).Replace("-", "");
				break;
			default:
				return false;
		}
		return true;
	}


	/// <summary>
	/// 获取写入单个寄存器/线圈请求报文
	/// </summary>
	/// <param name="slaveStation">从站地址</param>
	/// <param name="writeType">写入模式</param>
	/// <param name="startAdr">起始地址</param>
	/// <param name="value">要写入的值</param>
	/// <returns></returns>
	public static byte[] RTUBuildWriteRequest(int slaveStation, WriteType writeType, ushort startAdr, short value)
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
	///  获取写入多个寄存器/线圈请求报文
	/// </summary>
	/// <param name="slaveStation">从站地址</param>
	/// <param name="writeType">写入模式</param>
	/// <param name="startAdr">起始地址</param>
	/// <param name="values">要写入的值数组，一个元素一个寄存器</param>
	/// <param name="response">从站预期返回报文，用于校验</param>
	/// <returns></returns>
	public static byte[] RTUBuildWriteMultipleRequest(int slaveStation, WriteType writeType, ushort startAdr, ushort writeCount, byte[] values, out byte[] response)
	{
		//请求报文
		//站地址   功能码     起始地址高位     起始地址低位     写入数量高位       写入数量低位      字节数       写入值        CRC
		//1字节    1字节      1字节              1字节              1字节             1字节           1字节       N字节         2字节

		//响应报文
		//站地址   功能码     起始地址（高位）	起始地址（低位）	写入数量（高位）	写入数量（低位）	CRC16校验码
		//1字节    1字节      1字节             1字节               1字节                 1字节             2字节

		//写入数量:要写入的 线圈个数 或 寄存器个数
		//字节数量:实际要发送的数据所占的 字节总数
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


		// 将写入值存到字节数组
		List<byte> writeData = new List<byte>();
		writeData.AddRange(values);



		// 写入数量（高位在前）
		byte[] quantity = BitConverter.GetBytes(writeCount);
		if (BitConverter.IsLittleEndian) Array.Reverse(quantity);
		temp.AddRange(quantity);


		// 添加字节数 + 数据内容
		temp.Add((byte)writeData.Count);     // 字节数字段（1字节）
		temp.AddRange(writeData);             // 实际数据

		// 添加 CRC
		byte[] crc = CRC16(temp.ToArray());
		temp.AddRange(crc);

		// 构建响应报文（不含CRC）
		List<byte> resp = new List<byte> { (byte)slaveStation, (byte)writeType };
		resp.AddRange(start);  // 起始地址（大端序）
		resp.AddRange(quantity); // 寄存器数量（大端序）
								 // 为响应报文单独计算CRC
		byte[] respCRC = CRC16(resp.ToArray());
		resp.AddRange(respCRC);
		response = resp.ToArray();

		return temp.ToArray();
	}
	/// <summary>
	/// 将任意数据类型转换为字节数组
	/// </summary>
	/// <param name="value">输入值</param>
	/// <param name="dataType">数据类型</param>
	/// <returns></returns>
	public static byte[] ConvertValueToBytes(object value, DataType dataType)
	{
		byte[] bytes;
		//处理字节、寄存器序
		switch (dataType)
		{
			case DataType.Bool:
				//new object[] { true, false, true, true, false }会被打包成五个字节，只能用于写入一个线圈
				bytes = BitConverter.GetBytes(Convert.ToBoolean(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.ByteArray:
				bytes = (byte[])value;
				break;
			case DataType.Int16:
				bytes = BitConverter.GetBytes(Convert.ToInt16(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.UInt16:
				bytes = BitConverter.GetBytes(Convert.ToUInt16(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.Int32:
				bytes = BitConverter.GetBytes(Convert.ToInt32(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.UInt32:
				bytes = BitConverter.GetBytes(Convert.ToUInt32(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.Float:
				bytes = BitConverter.GetBytes(Convert.ToSingle(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.Double:
				bytes = BitConverter.GetBytes(Convert.ToDouble(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.Int64:
				bytes = BitConverter.GetBytes(Convert.ToInt64(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.UInt64:
				bytes = BitConverter.GetBytes(Convert.ToUInt64(value));
				if (BitConverter.IsLittleEndian) Array.Reverse(bytes);
				break;
			case DataType.HexString:
				string hexStr = value as string ?? throw new ArgumentException("HexString 值必须是字符串类型");
				if (hexStr.Length % 2 != 0)
					throw new ArgumentException("HexString 必须是偶数长度");
				bytes = new byte[hexStr.Length / 2];
				for (int i = 0; i < bytes.Length; i++)
				{
					string hexByte = hexStr.Substring(i * 2, 2);
					bytes[i] = byte.Parse(hexByte, System.Globalization.NumberStyles.HexNumber);
				}
				break;
			default:
				throw new ArgumentException($"不支持{dataType}类型");
		}
		if ((dataType == DataType.Int32 || dataType == DataType.UInt32 || dataType == DataType.Float))
		{
			// 交换前 2 字节和后 2 字节（模拟寄存器交换）
			if (bytes.Length >= 4)
			{
				byte[] swapped = new byte[4];
				Buffer.BlockCopy(bytes, 2, swapped, 0, 2); // 低位寄存器 -> 前
				Buffer.BlockCopy(bytes, 0, swapped, 2, 2); // 高位寄存器 -> 后
				bytes = swapped;
			}
		}
		else if ( (dataType == DataType.Int64 || dataType == DataType.UInt64 || dataType == DataType.Double))
		{
			// 64 位数据交换 4 个寄存器（假设每 2 字节是一个寄存器）
			if (bytes.Length >= 8)
			{
				byte[] swapped = new byte[8];
				Buffer.BlockCopy(bytes, 4, swapped, 0, 4); // 低位部分 -> 前
				Buffer.BlockCopy(bytes, 0, swapped, 4, 4); // 高位部分 -> 后
				bytes = swapped;
			}
		}
		return bytes;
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
	private static int transactionId = 0;
        private static ushort GetTransactionId()
       {
           return (ushort)(Interlocked.Increment(ref transactionId) & 0xFFFF);//0~65535
       }

	/// <summary>
	/// 构建TCP读取请求报文
	/// </summary>
	/// <param name="unitIdentifier">单元标识符（从站地址）</param>
	/// <param name="readType">读取模式</param>
	/// <param name="startAdr">起始地址</param>
	/// <param name="length">读取长度</param>
	/// <returns></returns>
	public static byte[] TCPBuildReadRequest(int unitIdentifier, ReadType readType, ushort startAdr, ushort length)
	{
		byte[] rtuRequest = Modbus.RTUBuildReadRequest(unitIdentifier, readType, startAdr, length);
		return BuildTCPFrame(rtuRequest.Take(rtuRequest.Length - 2).ToArray());//长度减2，去除CRC校验码
	}
	/// <summary>
	/// 根据读取请求返回报文解析数据字节
	/// </summary>
	/// <param name="response">从服务器接收到的字节数组</param>
	/// <returns>包含读取到的数据的字节数组。</returns>
	public static byte[] TCPParseReadResponse(byte[] response)
	{
		// 检查响应长度是否至少为MBAP头的长度（6字节）
		if (response.Length < 6)
			throw new ArgumentException("响应信息太短，无法成为有效的Modbus TCP响应。");

		// 检查事务处理标识符、协议标识符以及长度字段
		ushort responseTransactionId= BitConverter.ToUInt16(response, 0);
		if (BitConverter.IsLittleEndian)
		{
			responseTransactionId= (ushort)((response[0] << 8) | response[1]);
		}

		ushort protocolId = BitConverter.ToUInt16(response, 2);
		if (BitConverter.IsLittleEndian)
		{
			protocolId = (ushort)((response[2] << 8) | response[3]);
		}

		byte[] lengthBytes = new byte[2];
		Array.Copy(response, 4, lengthBytes, 0, 2);
		if (BitConverter.IsLittleEndian)
		{
			Array.Reverse(lengthBytes);
		}
		ushort length = BitConverter.ToUInt16(lengthBytes, 0);

		// 验证协议标识符是否为0x0000，表示使用的是Modbus协议
		if (protocolId != ProtocolIdentifier)
			throw new ArgumentException("响应中的协议标识符无效。");

		// 检查剩余的字节数是否与长度字段相匹配
		if (response.Length != 6 + length)
			throw new ArgumentException("长度字段与实际响应长度不匹配。");

		// 提取单元标识符（Unit Identifier），通常为1个字节
		byte unitIdentifier = response[6];

		// 检查功能码以确保是预期的读取响应之一
		if (!Enum.IsDefined(typeof(ReadType), (int)response[7]))
		{
			// 如果功能码不在 ReadType 枚举中，则抛出异常
			throw new ArgumentException($"响应中包含意外的功能码: {response[7]}。");
		}
		int byteCount = response[8]; // 获取实际数据的字节数

		// 提取真正的数据（跳过 Byte Count）
		byte[] data = response.Skip(9).Take(byteCount).ToArray();
		// 提取数据部分，跳过MBAP头（6字节）和单元标识符（1字节）以及功能码（1字节）以及字节数（1字节）
		//byte[] data = response.Skip(8).ToArray();

		return data;
	}
	/// <summary>
	/// 根据数据字节解析值
	/// </summary>
	/// <typeparam name="T"></typeparam>
	/// <param name="response"></param>
	/// <param name="result"></param>
	/// <param name="dataType"></param>
	/// <returns></returns>
	public static bool TCPParseReadResponse<T>(byte[] response, out T result, DataType dataType)
	{
		result = default(T);

		// 1. 首先获取原始数据部分
		byte[] data = TCPParseReadResponse(response);
		if (data == null || data.Length == 0)
		{
			return false;
		}

		// 2. 处理寄存器、字节序（Modbus 是大端序）
		if (data.Length > 1)
		{
			if (dataType == DataType.Int32 || dataType == DataType.UInt32 || dataType == DataType.Float)
			{
				if (data.Length >= 4)
				{
					byte[] swappedData = new byte[data.Length];
					Buffer.BlockCopy(data, 2, swappedData, 0, 2);
					Buffer.BlockCopy(data, 0, swappedData, 2, 2);
					data = swappedData;
				}
				if (BitConverter.IsLittleEndian) Array.Reverse(data);
			}
			else if (dataType == DataType.Double ||dataType == DataType.Int64 ||dataType == DataType.UInt64)
			{
				if (data.Length >= 8)
				{
					byte[] swappedData = new byte[data.Length];
					Buffer.BlockCopy(data, 4, swappedData, 0, 4);
					Buffer.BlockCopy(data, 0, swappedData, 4, 4);
					data = swappedData;
				}
				if (BitConverter.IsLittleEndian) Array.Reverse(data);
			}

			else if (dataType == DataType.Int16 || dataType == DataType.UInt16)
			{
				// 对于16位数据，直接反转整个数组
				if (BitConverter.IsLittleEndian) Array.Reverse(data);
			}
		}

		// 3. 根据数据类型转换结果
		try
		{
			switch (dataType)
			{
				case DataType.Bool when data.Length >= 1:
					/*bool*/
					result = (T)(object)(data[0] != 0);
					break;

				case DataType.Int16 when data.Length >= 2:
					/*short*/
					result = (T)(object)BitConverter.ToInt16(data, 0);
					break;

				case DataType.UInt16 when data.Length >= 2:
					/*ushort*/
					result = (T)(object)BitConverter.ToUInt16(data, 0);
					break;

				case DataType.Int32 when data.Length >= 4:
					/*int*/
					result = (T)(object)BitConverter.ToInt32(data, 0);
					break;

				case DataType.UInt32 when data.Length >= 4:
					/*uint*/
					result = (T)(object)BitConverter.ToUInt32(data, 0);
					break;

				case DataType.Float when data.Length >= 4:
					/*float*/
					result = (T)(object)BitConverter.ToSingle(data, 0);
					break;

				case DataType.Double when data.Length >= 8:
					/*double*/
					result = (T)(object)BitConverter.ToDouble(data, 0);
					break;

				case DataType.Int64 when data.Length >= 8:
					/*long*/
					result = (T)(object)BitConverter.ToInt64(data, 0);
					break;

				case DataType.UInt64 when data.Length >= 8:
					/*ulong*/
					result = (T)(object)BitConverter.ToUInt64(data, 0);
					break;

				case DataType.ByteArray:
					/*byte[]*/
					result = (T)(object)data;
					break;
				case DataType.HexString:
					// 将字节数组转换为16进制字符串
					/*A1B2*/
					result = (T)(object)BitConverter.ToString(data).Replace("-", "");
					break;

				default:
					return false;
			}
			return true;
		}
		catch
		{
			return false;
		}
	}

	/// <summary>
	/// 构建TCP写入单个寄存器/线圈请求报文
	/// </summary>
	public static byte[] TCPBuildWriteRequest(int unitIdentifier, WriteType writeType, ushort startAdr, short value)
	{
		byte[] rtuRequest = RTUBuildWriteRequest(unitIdentifier, writeType, startAdr, value);
		return BuildTCPFrame(rtuRequest.Take(rtuRequest.Length - 2).ToArray());
	}
	/// <summary>
	/// 构建TCP写入多个寄存器/线圈请求报文
	/// </summary>
	/// <param name="unitIdentifier">单元标识符（从站地址）</param>
	/// <param name="writeType">写入模式</param>
	/// <param name="startAdr">起始地址</param>
	/// <param name="values">要写入的值数组</param>
	/// <param name="response">从站预期返回报文，用于校验</param>
	/// <returns></returns>
	public static byte[] TCPBuildWriteMultipleRequest(int unitIdentifier, WriteType writeType, ushort startAdr, ushort writeCount, byte[] values, out byte[] response)
	{
		byte[] rtuRequest = RTUBuildWriteMultipleRequest(unitIdentifier, writeType, startAdr, writeCount, values, out byte[] rtuResponse);
		response = BuildTCPFrame(rtuResponse.Take(rtuResponse.Length - 2).ToArray());//用于校验从站返回的报文
		return BuildTCPFrame(rtuRequest.Take(rtuRequest.Length - 2).ToArray());//长度减2，去除CRC校验码
	}

	/// <summary>
	/// 构建完整的TCP帧，包括MBAP头和应用数据单元（ADU），其中ADU中不包含单元标识符
	/// </summary>
	private static byte[] BuildTCPFrame(byte[] pdu)
	{
		// 获取事务处理标识符
		ushort id = GetTransactionId();

		byte[] mbapHeader = new byte[6];

		// 事务处理标识符（2字节，大端序）
		byte[] idBytes = BitConverter.GetBytes(id);

		if (BitConverter.IsLittleEndian)
		  Array.Reverse(idBytes);
		// 将事务处理标识符复制到MBAP头部的前两个字节
		idBytes.CopyTo(mbapHeader, 0);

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

	/// <summary>
	/// 读取单个线圈（功能码 0x01）或离散输入（功能码 0x02）的值
	/// </summary>
	/// <param name="unitId">从站地址</param>
	/// <param name="readType">ReadType.Read01（线圈）或 ReadType.Read02（离散输入）</param>
	/// <param name="address">位地址</param>
	/// <returns>读取到的位值</returns>
	public static bool TCPReadSingleBit(int unitId, ReadType readType, ushort address)
	{
		//// 1. 构建请求（读取 1 个位）
		//byte[] request = TCPBuildReadRequest(unitId, readType, address, length: 1);

		//// 2. 发送请求并接收响应（需自行实现 TCP 通信）
		//byte[] response = SendTcpRequest(request);

		//// 3. 解析响应
		//if (RTUParseReadResponse(response, out byte[] data) && data.Length >= 1)
		//{
		//    // 4. 提取第 1 个位的值
		//    return (data[0] & 0x01) != 0;//如果读取 1 个线圈，会返回 1 个字节，但只有最低位是有效的，其余 7 位是填充的（可能是 0）
		//}
		//throw new Exception("Failed to read single bit from Modbus TCP device");
		return true;
	}
}