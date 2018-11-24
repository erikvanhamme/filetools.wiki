# Backuptool
## Introduction
The backuptool consists of a sqlite database holding meta-information about the files under control of the backuptool and the tool itself. The tool itself is a simple ruby script.

The tool is created for Linux systems. It was tested on a Ubuntu 16.04 LTS server and a Ubuntu 18.04 LTS desktop.

The test hardware consisted of 2 HP LTO-4 fibre channel drives and a QLE2564 fibre-channel adapter. Tests were done with one tape drive writing while the other is verifying. It is possible to run multiple writes at the same time, if your server can support the data-rates needed by both tape decks in parallel.
## Intended use and goals
The backuptool is intended to make making backups on LTO tape easy from Linux systems. Windows/Mac support is not a goal of the project.

As a secondary goal; the tapes created should be fully usable even if the tool that generated them is lost. To that end, the GNU tar tool is used in the background. To make restores as fast as possible, no spanning of data over multiple tapes is allowed by the tool itself. At the beginning of a tape is the manifest.txt file which describes the files contained on the tape together with their SHA1 checksum. If a tape is found, and the user has no idea what is on the tape, popping it in the drive and running:
`tar --occurrence=1 -xvf /dev/nst0 manifest.txt`
Should be a quick operation. The user can then scan the manifest to see what is on the tape.

The tool supports verifying the tape by reading the manifest.txt first and then matching all extracted files to the SHA1 checksum in the manifest.

The database (called catalog from now on) contains the following information about the files:
1. Absolute path
1. mtime
1. sha1 checksum
1. size
1. on_disk flag
The entry of note here is the on_disk flag. It is possible that a file will remain in the catalog, even if it is deleted from the server. As long as the file is on one of the tapes, the catalog will know about that file. It is therefore not deleted from the catalog. It's on_disk flag will be set to 0.
## Installation
Installation is painless on Ubuntu Linux. Since the tool is built to be as lightweight as possible, you will only need Ruby and the ruby sqlite3 bindings. It is however recommended to pull the tool via git, so you can get easy updates. The recommended installation procedure is outlined below:
```
sudo apt install ruby ruby-sqlite git
cd /usr/local/src
sudo git clone https://github.com/erikvanhamme/filetools.git
cd /usr/local/bin
sudo ln -s /usr/local/src/filetools/backuptool backuptool
mkdir -p ~/.local/share/backuptool
```
The catalog is stored in `~/.local/share/backuptool/backuptool.db`. It is created upon first execution of the tool.
## Command line
## Feature descriptions
## Use cases