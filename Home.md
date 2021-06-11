> What is a `tar.gz` file?

A tar.gz file is basically two files wrapped into one. The first one is a tar file (sometimes referred to as a [`tarball`](https://en.wikipedia.org/wiki/Tar_(computing))), a collection of files & folders wrapped into a single package. The tar file then gets compressed into a gz file, utilising the [`GNU zip (gzip)`](https://en.wikipedia.org/wiki/Tar_(computing)) compression algorithm.

This is a common pattern used in unix/linux environments to bundle multiple files for easier distribution or backup.

Tgz and tar.gz files are essentially the same thing, just with different file extension.

---

#### gzip <sup>[`commons-compress/examples`](https://commons.apache.org/proper/commons-compress/examples.html)</sup>

The implementation of the DEFLATE/INFLATE code used by this package is provided by the java.util.zip package of the Java class library.

Uncompressing a given gzip compressed file (you would certainly add exception handling and make sure all streams get closed properly):

```java
InputStream fin = Files.newInputStream(Paths.get("archive.tar.gz"));
BufferedInputStream in = new BufferedInputStream(fin);
OutputStream out = Files.newOutputStream(Paths.get("archive.tar"));
GzipCompressorInputStream gzIn = new GzipCompressorInputStream(in);
final byte[] buffer = new byte[buffersize];
int n = 0;
while (-1 != (n = gzIn.read(buffer))) {
    out.write(buffer, 0, n);
}
out.close();
gzIn.close();
```

Compressing a given file using gzip (you would certainly add exception handling and make sure all streams get closed properly):

```java
InputStream in = Files.newInputStream(Paths.get("archive.tar"));
OutputStream fout = Files.newOutputStream(Paths.get("archive.tar.gz"));
BufferedOutputStream out = new BufferedOutputStream(fout);
GzipCompressorOutputStream gzOut = new GzipCompressorOutputStream(out);
final byte[] buffer = new byte[buffersize];
int n = 0;
while (-1 != (n = in.read(buffer))) {
    gzOut.write(buffer, 0, n);
}
gzOut.close();
in.close();
```