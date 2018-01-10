Welcome to the LibreMonitor wiki!

Information on the FRAM

# FRAM 

The Freestyle Libre sensor uses a TI RF430TAL152H which has 244 blocks of FRAM that can be read via nfc using a normal read blocks command. The FRAM seems to be ordered in sections secured by a crc16 that comprise several blocks. We will go through the FRAM on a section per section basis. 

## Sensor State Section (Header)

The first section consists of three blocks of data. 

`[no|hx] 00 01 02 03 04 05 06 07 `  
`-------------------------------`         
`[  0|00] FD 61 18 19 01 00 00 00 `  
`[  1|01] 00 00 00 00 00 00 00 00 `  
`[  2|02] 00 00 00 00 00 00 00 00 `  

The first two bytes `FD 61` are the crc for this section. See [this](https://github.com/UPetersen/LibreMonitor/blob/master/LibreMonitor/Model/CRC.swift) swift code for crc calculation. Byte 0x04 denotes the current state of the sensor. The following states have been observed:

    0x01 ... sensor not yet started
    0x02 ... sensor in warm up phase
    0x03 ... sensor ready and working
    0x04 ... ??
    0x05 ... sensor is expired
    0x06 ... sensor failure

The meaning of all other bytes within this section is not yet understood.``