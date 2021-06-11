Online Tool : https://extract.me/  

Download [7-Zip](https://www.7-zip.org/download.html) 9.20 (2010-11-18) for Windows: `.7z	32-bit`	7-Zip Extra: 7z Library, SFXs for installers, Plugin for Fare Manager

```
C:\Yash\GZIP\7za920>7za l archive.gz

7-Zip (A) 9.20  Copyright (c) 1999-2010 Igor Pavlov  2010-11-18

Listing archive: archive.gz

--
Path = archive.gz
Type = gzip

   Date      Time    Attr         Size   Compressed  Name
------------------- ----- ------------ ------------  ------------------------
2021-06-11 17:00:02 .....           82          104  SampleText.txt
------------------- ----- ------------ ------------  ------------------------
                                    82          104  1 files, 0 folders
```

---

> [Class `GzipCompressorInputStream](https://commons.apache.org/proper/commons-compress/apidocs/org/apache/commons/compress/compressors/gzip/GzipCompressorInputStream.html) see also: https://datatracker.ietf.org/doc/html/rfc1952

compress data into gzip format and/or decompress data from gzip format.
   
A gzip file consists of a series of "members" (compressed data sets). The format of each member is specified in the following section.
```
  (if FLG.FNAME set)
   +=========================================+
   |...original file name, zero-terminated...| (more-->)
   +=========================================+
   
  (if FLG.FCOMMENT set)
   +===================================+
   |...file comment, zero-terminated...| (more-->)
   +===================================+
   
   CM (Compression Method)
      This identifies the compression method used in the file. CM = 0-7 are reserved.  CM = 8 denotes the "deflate"
      compression method, which is the one customarily used by gzip and which is documented elsewhere.
      
   XFL (eXtra FLags)
      These flags are available for use by specific compression methods.  The "deflate" method (CM = 8) sets these flags as
      follows:
        XFL = 2 - compressor used maximum compression,
               slowest algorithm
        XFL = 4 - compressor used fastest algorithm
        
   OS (Operating System)
      This identifies the type of file system on which compression took place.  This may be useful in determining end-of-line
      convention for text files.  The currently defined values are as follows:
      
      0 - FAT filesystem (MS-DOS, OS/2, NT/Win32)
      1 - Amiga
      2 - VMS (or OpenVMS)
      3 - Unix
      4 - VM/CMS
      5 - Atari TOS
      6 - HPFS filesystem (OS/2, NT)
      7 - Macintosh
      8 - Z-System
      9 - CP/M
      10 - TOPS-20
      11 - NTFS filesystem (NT)
      12 - QDOS
      13 - Acorn RISCOS
     255 - unknown
```