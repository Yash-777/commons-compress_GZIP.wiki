Online Tool : https://extract.me/  

Download [7-Zip](https://www.7-zip.org/download.html) 9.20 (2010-11-18) for Windows: `.7z	32-bit`	7-Zip Extra: 7z Library, SFXs for installers, Plugin for Fare Manager

```cmd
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

C:\Yash\GZIP\7za920>7za x archive.gz

7-Zip (A) 9.20  Copyright (c) 1999-2010 Igor Pavlov  2010-11-18

Processing archive: archive.gz

Extracting  SampleText.txt

Everything is Ok

Size:       82
Compressed: 104
```

----

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.util.HashMap;
import java.util.zip.Deflater;
import java.util.zip.GZIPInputStream;

import org.apache.commons.compress.compressors.gzip.GzipCompressorInputStream;
import org.apache.commons.compress.compressors.gzip.GzipCompressorOutputStream;
import org.apache.commons.compress.compressors.gzip.GzipParameters;

public class GZIP_Util {
    static String tempFilePath = "C:/Yash/GZIP/";
    
    // HTTP - InputStream to String [To decode bytes from an InputStream]
    public String getHTTPStreamContent(InputStream input, String encoding) throws IOException {
        byte[] httpResponse;
        String httpResponseString;
        httpResponse = org.apache.commons.io.IOUtils.toByteArray(input);
        System.out.println("Byte Array:"+httpResponse.toString());
        if (encoding == null) {
            httpResponseString = new String(httpResponse);
        } else if ( encoding.equalsIgnoreCase("GZIP") ) { // https://stackoverflow.com/a/3627442/5081877
            httpResponseString = getDeCompressedString(httpResponse);
        } else { // "ISO-8859-1", ";TF-8"
            httpResponseString = new String(httpResponse, encoding);
        }
        System.out.println("getHTTPStreamContent: Resposne - "+httpResponseString);
        return httpResponseString;
    }
    public String getDeCompressedString(byte[] zipBytes) {
        try {
            ByteArrayInputStream byteArrayInputStream = new ByteArrayInputStream(zipBytes);
            GZIPInputStream gzipInput = new GZIPInputStream( byteArrayInputStream );
            return org.apache.commons.io.IOUtils.toString(gzipInput);
        } catch (IOException e) {
            throw new java.io.UncheckedIOException("Error while decompression!", e);
        }
    }
    
    // SMTP - Attachment file compression to *.xml.gz and uncompressed to *.xml
    // https://www.javatips.net/api/org.apache.commons.compress.compressors.gzip.gzipcompressoroutputstream
    public static void compressCommons(InputStream streamSrc, String fileName, OutputStream gipStream) throws IOException {
        GzipParameters parameters = new GzipParameters();
        parameters.setCompressionLevel(Deflater.BEST_SPEED);
        parameters.setFilename( fileName );
        parameters.setModificationTime( (new java.util.Date()).getTime() );
        
        GzipCompressorOutputStream out = new GzipCompressorOutputStream(gipStream, parameters); // zipFile
        
        byte[] buf = new byte[10240];
        while (true) {
            int len = streamSrc.read(buf);
            if (len <= 0) {
                break;
            }
            out.write(buf, 0, len);
        }
        out.flush();
        out.close();
        streamSrc.close();
    }
    public static HashMap<String, ByteArrayOutputStream> unCompressCommons(InputStream gzipStream) throws IOException {
        HashMap<String, ByteArrayOutputStream> gzipContent = new HashMap<String, ByteArrayOutputStream>();
        
        //FileInputStream fin = new FileInputStream(compressInputFile);
        //BufferedInputStream bIn = new BufferedInputStream(fin);
        GzipCompressorInputStream gcis = new GzipCompressorInputStream( gzipStream );
        String filename = gcis.getMetaData().getFilename();
        System.out.println("GZIP File name :"+filename);
        
        ByteArrayOutputStream outStream = new ByteArrayOutputStream();
        byte[] buffer = new byte[1024];
        int len;
        while ((len = gcis.read(buffer)) != -1) {
            outStream.write(buffer, 0, len);
        }
        if (filename == null) {
            gzipContent.put("RawBytes", outStream);
            
            byte[] byteArray = outStream.toByteArray();
            System.out.println("Raw Bytes : "+ new String(byteArray, "UTF-8") );
        } else {
            gzipContent.put(filename, outStream);
            
            byte[] byteArray = outStream.toByteArray();
            System.out.println(filename+" : "+ new String(byteArray, "UTF-8") );
            
            org.apache.commons.io.FileUtils.writeByteArrayToFile(new File(tempFilePath+"commons/"+filename), byteArray);
        }
        return gzipContent;
    }
    
    public static void main(String[] args) throws Exception {
        String attachementFile = tempFilePath + "archive.gz";
        File zipFile_SMTP = new File(attachementFile);
    
        File textFile = new File(tempFilePath +"SampleText.txt"); // fahrplan_at_tennet_scheduling_eu.cer
        String zipData = "Gzip compress a single file, and the Tar is collecting files into one archive file";
        org.apache.commons.io.FileUtils.writeByteArrayToFile(textFile, zipData.getBytes());
        
        //compressCommons( IOUtils.toInputStream(zipData), null, new FileOutputStream(zipFile_SMTP));
        compressCommons( new FileInputStream( textFile ), textFile.getName(), new FileOutputStream( zipFile_SMTP ) );
        HashMap<String, ByteArrayOutputStream> uncompressedGZIPBytes = unCompressCommons( new FileInputStream( zipFile_SMTP ) );
        System.out.println("Map:"+ uncompressedGZIPBytes);
    }
}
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