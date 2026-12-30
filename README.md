# Whittlecut downloads

Cut, join and shrink video. Keep the original quality or convert it, all in one program. Free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/whittlecut-releases/releases/latest):

- **Windows:** `Whittlecut-<version>-Setup.exe`, for Windows 10 or 11, 64-bit
- **Mac with an Intel chip:** `Whittlecut-<version>-mac-intel.dmg`, for macOS 10.15 or newer
- **Mac with an Apple chip (M1 or newer):** `Whittlecut-<version>-mac-apple.dmg`, for macOS 11 or newer
- **Linux:** `Whittlecut-x86_64.AppImage`, for 64-bit Linux such as Linux Mint 22 or Ubuntu 24.04. Make it runnable (`chmod +x`), then open it.

The `.zip` files are for the updater on the Mac.

**Good to know**

- Your original files are never changed or replaced.
- Everything happens on your computer. Whittlecut only goes online to look for a new version (you can turn that off) and when you save a stream.
- Copy-protected DVDs and Blu-rays are refused.
- Updates install when you say so, and every one is checked against its SHA-256 file.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time. On a Mac, drag Whittlecut into Applications, open it once, close the message, then choose **Open Anyway** under System Settings, Privacy & Security.
- The Mac window needs Safari 15.4 or newer; macOS updates bring it.
- H.264 and H.265 work out of the box. If you want the x264 and x265 encoders as well, Settings shows how to add them.

**Command line:** on Windows, `whittle` comes with it, and `whittle help` lists everything it can do. On Linux and Mac, start the program with `--cli help`.

Whittlecut uses [FFmpeg](https://ffmpeg.org) 9.1 as a separate, unchanged program, under the LGPL version 3. The Windows files come from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) (commit 8cae55430e); the source is at https://git.ffmpeg.org/ffmpeg.git. The Linux files come from the same place, with [libva](https://github.com/intel/libva) 2.24 added. The Mac files are built from the FFmpeg n9.1 source. The other building blocks are listed in `LICENSES.txt`, which comes with the program.

More free apps: https://games.kb3dprints.com/#apps
