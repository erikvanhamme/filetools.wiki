# Filetools braindump
## Tar file overhead
* Ubuntu uses Unix Standard TAR (USTAR) which has an overhead of 512 bytes per file.
* Each file size is rounded up to the nearest 512 bytes boundary.
* The tar file is filled up to the end of the last started block (4Mb with filetools blocking factor).
* At least 2 full 512b blocks of zeroes are present at the end of the tar file. Tar will guarantee this, starting a new block if needed.