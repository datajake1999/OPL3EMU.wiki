Unlike formats such as WAV and MP3, which contain recordings of real instruments, MIDI is a set of instructions such as which instrument to use and which note to play. It is like sheet music for a computer. As a result, the same MIDI file played with a different setup will sound completely different.
Most modern MIDI synthesizers use libraries of samples called sound fonts to generate sound. OPL3EMU on the other hand, generates all sound from scratch by emulating the Yamaha OPL3 FM synthesis chip.
The OPL3 doesn't support MIDI on its own, so software will have to convert MIDI commands into OPL3 commands.
Many programs can do this, but the most notable ones are the Apogee sound system, DMX from Doom, and Windows 9x's sound blaster 16 driver.
This project accurately emulates All of these.
After the MIDI commands are converted into OPL3 commands, the commands are sent to an OPL3 emulator.
By default, the Nuked OPL3 emulator is used. This is the most accurate OPL3 emulator. As a result, this emulator core uses the most CPU. If your system can't handle the Nuked emulator that well, or if you just want to try a different core, you can switch to the DOSBox or MAME OPL3 emulators.
These emulators aren't quite as accurate as Nuked, but they use less CPU.
The driver can also write to a hardware chip, provided that you install inpout32.dll (inpoutx64.dll for 64-bit applications).
If you want to get hardware OPL3 on a modern system, try getting a PCI or PCI express sound card with the CMI8738 chipset.
The  OPL3 synth can be found at the I/O address of your card + 50. In my case, my CMI8738 is at address E000, so the FM synth is at E050.
The driver can also write the audio output of the emulator to a WAV file, as well as the OPL3 commands to a VGM file.
This driver runs on Windows 2000 or newer. The driver supports X86, X64, and IA64 platforms. However, I don't have any IA64  machines to verify that the driver works properly, but if someone has an IA64 machine, they can install the driver to test it.
If you are on Windows vista or later, you can install a MIDI Selector tool along with the driver. This is because MIDI Mapper was removed from the Control Panel in Windows Vista. In windows 8, Midi Mapper was removed completely. As a result, MIDI Selector will only select the default MIDI device used by Windows Media Player.


