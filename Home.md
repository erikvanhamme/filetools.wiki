# Filetools braindump
## Tar file overhead (pax format)
1. Each file in the tarball has the following overheads:
  * 512 bytes of pax metadata header
  * 512 bytes of pax metadata (for reasonable amounts of xattrs)
  * 512 bytes of file header
  * 0-511 zero padding bytes to fill the block calculate as: overhead = 512 - (filesize % 512)
1. The end of tarball marker consists of at least two 512 blocks of zeroes to denote the end of the tarball.
1. The tarball is padded to the nearest blocking limit marker with zeroes. Blocking limit is 8192 * 512 bytes or 4MB.
## Database changes for future
1. Add blocksize field to tape table.
1. Add created field to tapeset table.