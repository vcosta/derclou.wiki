Der Clou! - SDL Port v2.6

### Original version by
* neo Software Produktions GmbH

### Port by
* Vasco Alexandre da Silva Costa

### Thanks to
* [Thomas Trummer](http://www.antaresdesign.de/theclue!/) for the HSC music code and valuable insight
* Jens Granseuer for patches and bug reports

_Please read the [license summary](https://raw.github.com/vcosta/derclou/master/LICENSE) and the [neo license](https://raw.github.com/vcosta/derclou/master/publiclicencecontract.doc) before proceeding._

***

### Download Source Code
There are no binary packages available at this moment.

v2.6 source code (219K)

Der Clou! - _SDL Port_ requires _SDL 1.2.4_ to install.

### Instructions
To run the game type `derclou`.

Here is the command line usage:

    -------------------------------------------------------------------------------
    Syntax:
        derclou [-h] [-d[<num>]] [-f] [-m<num>] [-s<num>]
    Flags:
        -d[<num>]  - enable debug output (debug level [1])
        -f         - fullscreen mode
        -g<mode>   - graphics mode (normal,2x,linear2x)
        -h         - show help
        -m<num>    - set music volume to <num> (0-255)
        -s<num>    - set sfx volume to <num> (0-255)
        -t         - trainer
    -------------------------------------------------------------------------------

### Implementation

The game autodetects the following data files:
* Der Clou!
* Der Clou! CD-ROM
* Der Clou! Profidisk
* Der Clou! Profidisk CD-ROM

PC version only.

It also autodetects the language: German/English/French/Spanish/Slovak.

The game tries to load the datafiles from the directory pointed by the environment variable `DERCLOU_ROOTDIR`. Failing that it will try to load them from the _current directory_.

_`DERCLOU_ROOTDIR` seems busted. Please use the current directory for now._

The free datafiles _(German)_ can no longer be downloaded from the neo website. The website has been down for some time. I put these files in a tarball here (2.3M).

Just `cd` into the created directory and run `derclou` to play.

The _English_ datafiles have not been released by neo Software since they do not own the copyright for them. Not that you should have much trouble finding them...

### Bugs

Mouse control does not work properly. Please use the keys for now.

Enjoy! 

# Developer Info
The intro animation is stored in IFF ANIM format.
The PC sound samples are in VOC format. the text files are (IIRC) plain ISO-8859-1 text with (XOR) encryption.
The music IIRC is in HSC tracker format (Adplug can play it).
To do the music we use a Yamaha chip (i think it's the SoundBlaster or Adlib one) emulator.
The game images are also stored in IFF ILBM format.

The game was developed by "...and avoid panic." i assume it was a development team inside NEO.

The main game developer was AFAIK [Kaweh Kazemi](http://www.mobygames.com/developer/sheet/view/developerId,57034/) from Austria. Hannes Seifert wrote the sound code (HSC tracker).

The English translation was done by, I think, Kompart UK. 
