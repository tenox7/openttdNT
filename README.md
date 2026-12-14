# OpenTTD for Windows NT RISC

![ttdNT.png](ttdNT.png)

OG port to Alpha AXP by Nitton Åttiofyra aka 1984: https://www.youtube.com/watch?v=LyKl2UVg_As

This is a continuation, to support MIPS, PowerPC, Itanium, ARM, etc.

## PINT (Windows NT on the Raspberry Pi)

The releases have `ttd-pint35-arm.exe` for PINT 3.5 and `ttd-pint40-arm.exe` for PINT 4.0.
Put it in the folder of `release.zip`, with the data. They were built with the PINT SDK in Docker
([tenox7/pint35sdk](https://hub.docker.com/r/tenox7/pint35sdk) for PINT 3.5,
[tenox7/pint40sdk](https://hub.docker.com/r/tenox7/pint40sdk) for PINT 4.0;
their page tells how to set them up once):

```
docker run --rm -v msvc-arm32:/opt/msvc -v "$PWD":/src tenox7/pint40sdk nmake
```

NT 3.5 cannot change the display mode, so on PINT 3.5 the game always runs in a window.

## Windows XP on ARM64

The game also builds for Windows XP on ARM64 with Microsoft C for ARM64 and the kit of
[PiXPSP1](https://github.com/danifunker/PiXPSP1) (a port of Windows XP SP1 to ARM64, for the Raspberry Pi 4 and QEMU): XP's ARM64 headers,
import libraries and msvcrt.dll. `nmake`, with the Makefile as it is. Built, not run yet.
