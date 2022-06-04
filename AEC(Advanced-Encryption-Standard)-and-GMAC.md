has symmetric key, symmetric block cypher
1. Key generation
2. Round

** Key generation
if we want to 'HWANGBO!HWANGBO!' 16 words into cypher text

H -> 48(Hexadecimal) -> 8 bit

'HWANGBO!HWANGBO!' -> 8 bit * 16 = 128 bit

1. Change words into hexadecimal

| 48 | 57 | 41 | 4e | 47 | 42 | 4f | 21 | 48 | 57 | 41 | 4e | 47 | 42 | 4f | 21 |
-------------------- ------------------- ------------------- -------------------
     1st column          2nd column          3rd column          4th column

Key state

'HWAN' : 1st column of key state

'GBO!' : 2nd column of key state

'HWAN' : 3rd column of key state

'GBO!' : 4th column of key state


   key state    
| 48 47 48 47 |\n
| 57 72 57 72 | \n
| 41 4f 41 4f | \n
| 4e 21 4e 21 |\n

*** Last column to rotate




*** Overall procedure
Pain Text(128 bit) --- Key(128/192/256 bit)
         |                     |
         |                     |
AEC Encryption ----------------
         |
         |
Cypher Text(128 bit)

*** Detail
