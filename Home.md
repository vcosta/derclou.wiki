# Der Clou! - SDL Port

### Original version by
* neo Software Produktions GmbH

### Port by
* Vasco Alexandre da Silva Costa
: <a href='https://ko-fi.com/vascoalexandre' target='_blank'><img height='35' style='border:0px;height:46px;' src='https://az743702.vo.msecnd.net/cdn/kofi3.png?v=0' border='0' alt='Buy Me a Coffee at ko-fi.com' />

### Thanks to
* [Thomas Trummer](http://www.antaresdesign.de/theclue!/) for the HSC music code and valuable insight
* Jens Granseuer for patches and bug reports

_Please read the [license summary](https://raw.github.com/vcosta/derclou/master/LICENSE) and the [neo license](https://raw.github.com/vcosta/derclou/master/publiclicencecontract.doc) before proceeding._

## Instructions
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

The free datafiles (German) can no longer be downloaded from the neo website. The website has been down for some time. I put these files in a tarball here (2.3M).

Just `cd` into the created directory and run `derclou` to play.

The English datafiles have not been released by neo Software since they do not own the copyright for them. Not that you should have much trouble finding them...

### Bugs

Mouse control does not work properly. Please use the keys for now.

Enjoy! 

# Developer Info
The intro animation is stored in [IFF-ANIM](http://wiki.amigaos.net/wiki/ANIM_IFF_CEL_Animations) format. The game images are also stored in [IFF-ILBM](http://wiki.amigaos.net/wiki/ILBM_IFF_Interleaved_Bitmap) format.
The text files are (IIRC) plain [Latin-1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1) text (XOR) encrypted with a 1 byte key.

The PC sound samples are in [Creative Voice (VOC)](http://sox.sourceforge.net/AudioFormats-11.html) format. The music is in [HSC-Tracker](http://www.pouet.net/prod.php?which=64313) format ([AdPlug](http://adplug.sourceforge.net/) can play it).
To play the music we use a Yamaha OPL chip emulator.

The game was developed by "...and avoid panic." I assume it was a development team inside neo.

AFAIK the main game developer was [Kaweh Kazemi](http://www.mobygames.com/developer/sheet/view/developerId,57034/) from Austria. Hannes Seifert wrote the sound code (HSC-Tracker). Both were neo Software Produktions (Vienna, Austria) founders.

The English translation was done by, I think, someone at Kompart UK. 
