# Whittlecut downloads

Cut, join and shrink video. Keep the original quality or convert it, all in one program. Free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/whittlecut-releases/releases/latest):

- **Windows:** `Whittlecut-<version>-Setup.exe`, for Windows 10 or 11, 64-bit
- **Mac:** coming soon
- **Linux:** `Whittlecut-x86_64.AppImage`, for 64-bit Linux such as Linux Mint 22 or Ubuntu 24.04. Make it runnable (`chmod +x`), then open it.

**Good to know**

- Your original files are never changed or replaced.
- Everything happens on your computer. Whittlecut only goes online to look for a new version (you can turn that off) and when you save a stream.
- Copy-protected DVDs and Blu-rays are refused.
- Updates install when you say so, and every one is checked against its SHA-256 file.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time.
- H.264 and H.265 work out of the box. If you want the x264 and x265 encoders as well, Settings shows how to add them.

**Command line:** on Windows, `whittle` comes with it, and `whittle help` lists everything it can do. On Linux, start the program with `--cli help`.

Whittlecut uses [FFmpeg](https://ffmpeg.org) 9.1 as a separate, unchanged program, under the LGPL version 3. The Windows files come from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) (commit 8cae55430e); the source is at https://git.ffmpeg.org/ffmpeg.git. The Linux files come from the same place, with [libva](https://github.com/intel/libva) 2.24 added. The other building blocks are listed in `LICENSES.txt`, which comes with the program.

More free apps: https://games.kb3dprints.com/#apps
