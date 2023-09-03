# Logging Format

During runtime, variables and real time information is stored to flash memory for logging and auditing purposes.

## File Formats

Each log file starts with a header and ends with a footer:

The header is 8 bytes hex:

<div>

```plaintext
FE ED 0F FB AD C0 FF EE
```

</div>And the footer is 8 bytes hex:

<div>

```plaintext
FE ED 00 0B AD C0 FF EE
```

</div>The data is stored in memory in binary format for efficiency. The first 2 bytes form a 16-bit mask. The most significant bit is set to indicate this is a mask for a regular sample. The mask bits are set to indicate this sample contains that value, and the value will follow in order.

The order of each logged variable is implied by the value of its mask bit. If mask bit 0 is for timestamp and mask bit 1 is for GPS coordinates, the timestamp would appear before the GPS coordinates in the log. The variable sizes are also explicitly set according to the table below.

<table>
<tr>
<th>Field</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>Timestamp</td>
<td>uint64</td>
<td>RTC value in ms</td>
</tr>
<tr>
<td>Latitude</td>
<td>float</td>
<td>latitude value</td>
</tr>
<tr>
<td>Longitude</td>
<td>float</td>
<td>longitude value</td>
</tr>
<tr>
<td>Speed</td>
<td>uint8</td>
<td>mph speed</td>
</tr>
<tr>
<td>zone</td>
<td>uint8</td>
<td>zone number</td>
</tr>
<tr>
<td>RSSI</td>
<td>int16</td>
<td>signal strength in dBm</td>
</tr>
<tr>
<td>SNR</td>
<td>uint16</td>
<td>Signal to noise ratio</td>
</tr>
<tr>
<td>GlobalFlag</td>
<td>uint8</td>
<td>Global flag state according to this device</td>
</tr>
<tr>
<td>IndividualFlag</td>
<td>uint8</td>
<td>Individual flag state according to this device</td>
</tr>
<tr>
<td>externalVoltage</td>
<td>uint16</td>
<td>Voltage measured at external input in mV</td>
</tr>
<tr>
<td>BackupVoltage</td>
<td>uint16</td>
<td>Voltage measured at backup battery input in mV</td>
</tr>
<tr>
<td>Temperature</td>
<td>int8</td>
<td>Display unit temperature in degrees C</td>
</tr>
<tr>
<td>Photo Sensor Brightness</td>
<td>uint16</td>
<td>Average lux value used for dimming</td>
</tr>
<tr>
<td>Command Counter</td>
<td>uint8</td>
<td>the lower 8 bits of the received command counter</td>
</tr>
<tr>
<td>Button Mask</td>
<td>uint8</td>
<td>A mast of the current button states. Bit[0] is button 1, Bit[1] is button 2.</td>
</tr>
<tr>
<td>Motion Accelerometer</td>
<td>int16_t[3]</td>
<td>x,y,z values of motion accelerometer, scaled to maximum of +/-2G on V1 and V2 hardware (prior to 0.9.0) and +/- 1.5G on Reviison 3 hardware. Units are in mg, e.g. 12345 = 12.345G.</td>
</tr>
<tr>
<td>Hi-G Accelerometer</td>
<td>int8_t[3]</td>
<td>

x,y,z values of high G accelerometer.

**Version 1,2:** units are mg x 100., e.g. 123 = 12.3G\
**Version 3:** units are G, e.g. -123 = -123 G.
</td>
</tr>
<tr>
<td>Display Flags</td>
<td>uint8_t[2]</td>
<td>

byte 0: the 8 bit code of the flag currently displayed.<br>byte1: the type of flag:<br>1 = Global,<br>2 = Local,<br>3 = Individual,<br>4 = Error pr Debug message
</td>
</tr>
</table>

## Versions

### Version 1

Version 1 has a variable header:

```plaintext
	timeMs_t	startTime;		//<! [64 bits] the start time of this log
	uint8_t		version;		//<! the protocol version of this session
	uint16_t	samplePeriodMs;		//<! the sample period for each sample
```

The Mask bits are set according to the following:
| Name | Mask value |
|------|------------|
| RUN_TIME_MASK_LATITUDE | 0x0001 |
| RUN_TIME_MASK_LONGITUDE | 0x0002 |
| RUN_TIME_MASK_ZONE | 0x0004 |
| RUN_TIME_MASK_SPEED | 0x0008 |
| RUN_TIME_MASK_RSSI | 0x0010 |
| RUN_TIME_MASK_SNR | 0x0020 |
| RUN_TIME_MASK_GLOBAL_FLAG | 0x0040 |
| RUN_TIME_MASK_INDIVIDUAL_FLAG | 0x0080 |
| RUN_TIME_MASK_5V_BATT_V | 0x0100 |
| RUN_TIME_MASK_VBAT_BATT_V | 0x0200 |
| RUN_TIME_MASK_TEMPERATURE | 0x0400 |
| RUN_TIME_MASK_PHOTO_RAW | 0x0800 |
| RUN_TIME_MASK_COMMS_COMMAND_CTR | 0x1000 |
| RUN_TIME_MASK_BUTTON_MASK | 0x2000 |
| RUN_TIME_MASK_M_ACC | 0x4000 |
| RUN_TIME_MASK_H_ACC | 0x8000 |

### Version 2, Version 3

Version 2 and version 3 share the same structure, and only differ in resolution.

```plaintext
	timeMs_t	startTime;		//<! [64 bits] the start time of this log
	uint8_t		version;		//<! the protocol version of this session
	uint16_t	samplePeriodMs;		//<! the sample period for each sample
	uint16_t	timeStampSamples;	//<! the number of samples between each timestamp
```

The Mask bits are set according to the following:
| Name | Mask value |
|------|------------|
| RUN_TIME_MASK_SEQUENCE_SAMPLE | 0x8000 |
| RUN_TIME_MASK_TIMESTAMP | 0x0001 |
| RUN_TIME_MASK_LATLONSPEED | 0x0002 |
| RUN_TIME_MASK_ZONE | 0x0004 |
| RUN_TIME_MASK_LORASIGNAL | 0x0008 |
| RUN_TIME_MASK_GLOBAL_FLAG | 0x0010 |
| RUN_TIME_MASK_INDIVIDUAL_FLAG | 0x0020 |
| RUN_TIME_MASK_5V_BATT_V | 0x0040 |
| RUN_TIME_MASK_VBAT_BATT_V | 0x0080 |
| RUN_TIME_MASK_TEMPERATURE | 0x0100 |
| RUN_TIME_MASK_PHOTO_RAW | 0x0200 |
| RUN_TIME_MASK_COMMS_COMMAND_CTR | 0x0400 |
| RUN_TIME_MASK_BUTTON_MASK | 0x0800 |
| RUN_TIME_MASK_M_ACC | 0x1000 |
| RUN_TIME_MASK_H_ACC | 0x2000 |
| RUN_TIME_MASK_DISPLAY_FLAGS | 0x4000 |

### Version 4

Version 4 only changes the header, the reporting structure remains constant.

```plaintext
	timeMs_t		startTime;		//<! the start time of this log
	uint8_t			version;		//<! the protocol version of this session
	commsDeviceId_t		did;			//<! the device DID
	uint8_t[4]		brVer;			//<! the bootrom version as x.x.x.x
	uint8_t[4]		alVer;			//<! the apploader version as x.x.x.x
	uint8_t[4]		fwVer;			//<! the firmware version as x.x.x.x
	uint16_t		samplePeriodMs;		//<! the sample period for each sample
	uint16_t		timeStampSamples;	//<! the number of samples between each timestamp
```

### Version 5

Version 5 adds framing for each log entry.

Each log entry  starts with a header and ends with a footer:

The header is 2 bytes hex:

<div>

```plaintext
54 E9
```

</div>And the footer is 2 bytes hex:

<div>

```plaintext
90 C4
```

</div>

## Crash Logging

Crash logging on **version 2** and earlier uses raw 16-bit data from the high G accelerometer.

From **Version 3** on, crash logs represent data as a signed 16-bit integer representing G x10, such that 1234 represents 123.4G.