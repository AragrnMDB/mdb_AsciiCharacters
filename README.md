# mdb_AsciiCharacters

Include files that declare uint8_t arrays that are character dot matrixes 8 high by x wide.  

I used them to display scrolling messages on the led array on the UNO R4 Wifi.  

Example:

```` c++
  uint8_t c_8hxw_a[8][5] = {
    { 0, 0, 0, 0, 0 },
    { 0, 0, 0, 0, 0 },
    { 0, 0, 1, 1, 0 },
    { 0, 1, 0, 0, 1 },
    { 0, 1, 0, 0, 1 },
    { 0, 1, 0, 1, 1 },
    { 0, 0, 1, 0, 1 },
    { 0, 0, 0, 0, 0 },
  };
````

Where the array name is made up of:  
- "c_" for character
- "8h" for 8 high
- "xw" for x wide
- "-a" the letter (lower case "a")

Individual "pixels" are referenced:

```` c++
  c_8hxw_a[row][col]
````
