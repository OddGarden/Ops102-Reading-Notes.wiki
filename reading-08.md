# [What is an ISO file?](https://www.lifewire.com/iso-file-2625923):
> It was interesting to learn how "burning" a CD  still has a place in tech today. While it is files rather than an actual CD, I was impressed at how quick and simple a process it is now. 
## What is an ISO File?
> It is a file where the contents of the file is a duplicate of something useful provided it can be open and executed. 
## How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
> By burning an ISO file to a CD, DVD, or removable media. This means the contents of the file will be assembled by the OS wizard used suring the process. Following the OS wizard instructions the file will be burned to the desired location (hard drive, usb drive etc)
## How do you create an ISO file?
> Third-Party Tool Required for Windows
> * Windows doesn't have a built-in way of creating ISO image files, so you'll need to download a program to do it for you. 


> Create ISO Images in macOS and Linux
> * Making an ISO in macOS is possible with included tools.
> * Open Disk Utility. You can do this via Applications > Utilities > Disk Utility.
> * Go to File > New Image > Image from [device name].
> * Name the new file and pick where to save it.
> There are also options to change format and encryption settings.
> * Choose Save to make the image file.
> * When finished, select Done.
> * Once you have the CDR image, you can convert it to ISO via this terminal [command](https://www.lifewire.com/what-is-a-command-2625828):

          hdiutil convert /path/originalimage.cdr -format UDTO -o /path/convertedimage.iso
> * To convert the ISO to [DMG](https://www.lifewire.com/dmg-file-2620719), execute this from the terminal on your Mac:

         hdiutil convert /path/originalimage.iso -format UDRW -o /path/convertedimage.dmg
> * In either case, replace /path/originalimage with the path and filename of your CDR or ISO file, and /path/convertedimage with the path and filename of the ISO or DMG file you want to create.
> * On Linux, open up a terminal window and execute the following, replacing /dev/dvd with the path to your optical drive and /path/image with the path and filename of the ISO you're making:

        sudo dd if=/dev/dvd of=/path/image.iso

## How do you mount an ISO file?
> Open the file with a "disc emulator". Choose a drive letter that the ISO file should represent. Even though this drive letter is a virtual drive, Windows sees it as a real one, and you can use it as such, too.

## Things I want to know more about
> * How do you know when an ISO file has been compromised?
> * Can ISO files get corrupted?
> * Is it possible to install Windows OS to a local mac computer? 
