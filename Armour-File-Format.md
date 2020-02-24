Armour file format

| Data Type | Name | Example | Note |
| --- | --- | ---: | --- |
| int | file version | 13
| ascii-string | skin header | AW-SKIN-START |
| ascii-string | properties header | PROPS-START |
| properties | skin properties | see below for formatting |
| ascii-string | properties footer | PROPS-END |
| ascii-string | skin type header | TYPE-START |
| utf8-string | skin type registry name | "armourers:head" |
| ascii-string | skin type footer | TYPE-END |
| ascii-string | skin paint header | PAINT-START |
| boolean | have paint | true |
| 2048*int<br/>*only if have paint was true* | rgbt pixel data | true | first 3 bytes are rbg last byte is for paint type |
| ascii-string | skin paint footer | PAINT-END |
| int | skin parts count | 3 |
| skin-part<br/>*for each skin part count* | skin part | see below for formatting |
| ascii-string | skin footer | AW-SKIN-END |
```

int				number of skin parts
for each skin part
	Skin part see below
ascii-string			skin footer			should read "AW-SKIN-END"
---------------------


---Skin Properties---
int				properties count		number of properties to read
for each property
	utf8-string		property key
	byte			data type			0 = string, 1 = int, 2 = double, 3 = boolean
	type from last byte	property value
---------------------


------Skin Part------
ascii-string			skin part header		should read "PART-START"
ascii-string			skin part registry name		should be something like "armourers:legs.left"
int				number of skin cubes
for each skin cube
	byte			cube id				0 = normal, 1 = glowing, 2 = glass, 3 = glassGlowing
	byte			x				x position relative to part origin
	byte			y				y position relative to part origin
	byte			z				z position relative to part origin
	for each cube side (*6)
		byte		red				red
		byte		green				green
		byte		blue				blue
		byte		paint type			see
int				number of markers
for each markers
	byte			x
	byte			y
	byte			z
	byte			face
ascii-string			skin part footer		should read "PART-END"
---------------------
```
Please remember java uses big endian byte order!
All strings start with an unsigned short that holds the string length in bytes.