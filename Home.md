# Filetools braindump
## Tar file overhead
* Ubuntu uses Unix Standard TAR (USTAR) which has an overhead of 512 bytes per file.
* The tar file is filled up to the end of the last started block (4Mb with filetools blocking factor).
* At least 2 full 512b blocks of zeroes are present at the end of the tar file. Tar will guarantee this, starting a new block if needed.

In summary:

Minimum overhead = (N * 512) + 1024

Maximum overhead = (N * 512) + (B * 512)

Where:

N = number of files in the tarball.

B = Tar blocking factor. (20 by default, 8192 for filetools)

To calculate exact tarball size:
1. Sum sizes of all files in the tarball.
1. Add N * 512 bytes for the file headers in the tarball.
1. Calculate modulo of result of step 2 with (blocking factor * 512)
  1. If modulo < 1024: tarball size = size without footer + module + (blocking factor * 512)
  1. If modulo >= 1024: tarball size = size without footer - modulo + (blocking factor * 512)
1. Total overhead = tarball size - sum of all file sizes in tarball.