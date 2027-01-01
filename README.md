# Awesome Windows Specific FOSS #

A curated list of windows specific, native (Windows specific C# is legal though) Free Open Source software. This list contains *MOSTLY* [open source][1]
code (as defined by the linked Open Source Definition), and sellers providing source, who aren't evil for physical resources.

This is released under a Creative Commons-Attribution-ShareAlike license,
version 4 (SPDX code ``CC-BY-SA-4.0``). You can find its text in the LICENSE file.


**Note for contributors:** If you want to make a pull request, please read
CONTRIBUTING.md first.

## Contents ##

* [Editors](#editors)
* [Programming](#programming)
* [SysTools](#systools)
* [FileManagers](#filemanagers)
* [NetTools](#nettools)
* [Communications](#communications)
* [Multimedia](#multimedia)
* [Gaming](#gaming)
* [Others](#others)
* [Viewers](#viewers)

## Editors ##

* [Akelpad](https://akelpad.sourceforge.net/en/download.php) - It is is an open source editor for plain text. It is designed to be a small and fast. [LICENCE NOT CLEAR HELP WANTED]

* [Koru](https://github.com/koruworks/mono) - Local-first desktop workspace for notes, documents and files, written in Rust. Native Windows x86-64 build (also available for macOS on Apple silicon); imports Evernote, Notion, OneNote and Markdown. [`MPL-2.0`][MPL-2.0]
* [Knovum](https://github.com/madebyzan/knovum) - Local-first AI knowledge workspace on an infinite canvas; Windows x64 and macOS builds, on-device transcription (whisper.cpp) and OCR (PP-OCR), hybrid keyword and vector search, answers that cite the paragraph or timestamp they came from, and a loopback MCP server with 11 tools. [MIT][MIT]

* [Metapad](https://github.com/alexd/metapad) - Metapad: fast, tiny and powerful Windows notepad replacement.  [GPL-3.0-only]

* [Notepad++](https://notepad-plus-plus.org/) - Notepad++ is a free (as in “free speech” and also as in “free beer”) source code editor and Notepad replacement that supports several languages. Running in the MS Windows environment, its use is governed by [GNU General Public License][GPL-2.0-only].

* [Pin](https://sonnik73.github.io/Pin/) - Offline planner and Markdown note editor for Windows x64, with recurring tasks, a daily journal, and a focus timer. Available as an MSI or portable ZIP. [`GPL-3.0-only`][GPL-3.0-only]
* [Voltura Markdown](https://markdown.voltura.se/) - Portable Markdown reader and editor for Windows 10 and 11 with side-by-side live preview, synchronized scrolling and HTML export. [`MIT`][MIT]

* [WinVI](https://winvi.de/en/) - WinVi is a free editor for MS Windows. [GPL-2.0-or-later]
* [Notepad3](https://github.com/rizonesoft/Notepad3) - Notepad like text editor based on the Scintilla source code. Notepad3 based on code from Notepad2 and MiniPath on code from metapath. 


## Programming ##

* [Dev-C++](https://github.com/Embarcadero/Dev-Cpp) - A fast, portable, simple, and free C/C++ IDE. Dev C++ has been downloaded over 67,796,885 times since 2000 [GNU General Public License][GPL-2.0-or-later].

* [Euler Math Toolbox](https://www.euler-math-toolbox.de/download.html) - A powerful math program combining numerical and symbolic tools (using the open computer algebra system Maxima) in one free and open source package [GNU General Public License][GPL-2.0-only].

* [RadAsm](https://github.com/mrfearless/RadASM2) - RadASM is a lightweight IDE tool for all kinds of programmers who are looking for a straightforward application in which to edit their code. *Public Domain*

* [Sally IDE](https://sallyide.sourceforge.net/) - A simple C++ IDE, part of SmartWin++ [GPL-2.0-or-later]

* [SwiftPeek](https://github.com/Michalogene/swiftpeek) - Local, interactive SwiftUI previews on Windows, with hot reload and a built-in MCP server for coding agents. [`MIT OR Apache-2.0`](https://github.com/Michalogene/swiftpeek#license)

* [Visual Masm](https://github.com/ThomasJaeger/VisualMASM) - Assembly IDE for Microsoft MASM [MIT]

* [Winasm Studio](https://github.com/christianezeani/winasm-studio) - Assembly IDE for Microsoft Windows [MIT]

* [Visual Leak Detector](https://github.com/KindDragon/vld) - Visual Leak Detector for Visual C++ 2008-2015 [LGPL-2.0-only]:


## SysTools ##

* [7-zip](https://www.7-zip.org/) - 7-Zip is a file archiver with a high compression ratio. [LGPL-2.0-only]  **The most of the code is under the GNU LGPL license. Some parts of the code are under the BSD 3-clause License. Also there is unRAR license restriction for some parts of the code.**

* [Archive Labs](https://protagonistlabs.app/archivelabs/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - Archive manager built on 7-Zip that opens 7z, ZIP, RAR, TAR and ISO, makes 7z, ZIP and TAR with AES-256 passwords for 7z and ZIP, and lets files be dragged in and out ([source code](https://github.com/limburatorul/archive-labs)). [`MIT`][MIT]
* [AutoHotkey](https://www.autohotkey.com/) - Windows scripting language for desktop automation, custom hotkeys, hotstrings, and GUI/window macros. [`GPL-2.0-or-later`][GPL-2.0-or-later]

* [Awayra](https://awayra.github.io/AWAYRA-WPF/) - Windows break reminder with separate eye and movement timers, optional sounds, and idle-aware scheduling. [`GPL-3.0-only`][GPL-3.0-only]
* [BudsBar](https://github.com/megatocha/BudsBar) - Windows 11 taskbar widget with the charge of Bluetooth headphones (Galaxy Buds, AirPods, some Google Fast Pair models) and the listening time left, counted from the measured drain of each earbud. [`MIT`][MIT]
* [Bulk Crap Uninstaller](https://www.bcuninstaller.com/) - Bulk software uninstaller for Windows that detects and removes orphaned leftovers, Windows Store apps, and broken installers cleanly. [`Apache-2.0`][Apache-2.0]
* [Caffeine for Windows](https://caffeine-win.vercel.app) - Tray timer that keeps the PC awake with 5-60 minute presets or an indefinite hold, with auto-reset on activity and reactivation after wake. [`MIT`][MIT]
* [Clickless](https://github.com/smresponsibilities/clickless) - Keyboard-driven pointer navigation with two-letter screen grids, Vi-style H/J/K/L movement and low-level OS hooks. Windows primary, Linux and macOS experimental. [`MIT OR Apache-2.0`][MIT OR Apache-2.0]
* [Codex Quota Overlay](https://cpys.github.io/codex-quota-overlay/) - Windows desktop overlay and local quota dashboard for Codex, with read-only rate-limit, pace, forecast, history, and activity views. [`MIT`][MIT]
* [Download More SSD](https://github.com/HarshDubey23/download-more-ssd) - A Windows utility that uses built-in compression to reclaim disk space from installed programs, with an undo option. [`MIT`][MIT]

* [Desk Labs](https://protagonistlabs.app/desklabs/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - 3D desktop in the spirit of BumpTop: icons with physics that can be thrown, stacked in piles and pinned to the walls ([source code](https://github.com/limburatorul/desk-labs)). [`Apache-2.0`][Apache-2.0]
* [Disk Labs](https://protagonistlabs.app/disklabs/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - Partition manager that resizes, moves and clones partitions, backs them up to .img, .vhd or .zip, and reads SMART and NVMe health ([source code](https://github.com/limburatorul/disk-labs)). [`MIT`][MIT]
* [Display Labs](https://protagonistlabs.app/displaylabs/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - Puts windows back where they were after a full-screen game changes the resolution, and lines wallpapers up across mixed monitors ([source code](https://github.com/limburatorul/display-labs)). [`MIT`][MIT]
* [Driver Readiness Inspector](https://github.com/titanfyre/Driver-Readiness-Inspector) - Read-only native Windows driver diagnostics with PnP problem codes, service/filter configuration, cached embedded-signature evidence and local HTML/JSON reports; no added driver. [`MIT`][MIT]
* [EarTrumpet](https://eartrumpet.app/) - Volume control app for Windows with per-application volume sliders, device routing, and default audio device switching. [`MIT`][MIT]
* [Flow Launcher](https://www.flowlauncher.com/) - Quick file search and app launcher for Windows with extensible plugin, web search, and system command workflows. [`MIT`][MIT]
* [Hatch](https://openhatch.app/) - Windows desktop app for discovering GitHub projects, finding installers and tracking releases. [`MIT`][MIT]
* [HotkeyScan](https://protagonistlabs.app/hotkeyscan/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - Finds which program is holding a key combination, from a kernel probe, Windows' own shortcuts and the hotkeys other apps declare ([source code](https://github.com/limburatorul/hotkeyscan)). [`MIT`][MIT]
* [LatchLayout](https://github.com/stanczykwyatt/latchlayout) - Configurable hold-trigger workspace launcher for apps, browser profiles, URLs, and display layouts on Windows 11 (preview). [`MIT`][MIT]
* [Lidless](https://yang-yty123.github.io/screen-off-keep-awake/) - Turns the laptop panel truly off, backlight and all, while the machine keeps running at full speed, so long jobs are not interrupted; any key wakes it without locking the screen. [`MIT`][MIT]

* [Monitorian](https://github.com/emoacht/Monitorian) - Windows desktop tool to adjust the brightness of multiple monitors, including external displays via DDC/CI, from the system tray. [`MIT`][MIT]

* [NKS Task Manager](https://github.com/nks-hub/nks-taskmgr) - Process and system monitor for Windows 10 and 11 with a WinUI 3 interface on a C++20 core: processes, services, users, startup items, open TCP ports and a 30-day history of CPU and memory. [`MIT`][MIT]

* [Nothing](https://navdeesh-official.github.io/Nothing/) - Native .NET 10 WPF desktop AI assistant for Windows 10 and 11 with local llama.cpp GGUF models, a built-in Hugging Face model library, offline Whisper speech, document Q&A, editable Office export, local Stable Diffusion, Computer Use, and a loopback MCP server ([source](https://github.com/Navdeesh-Official/Nothing)). [`MIT`][MIT]
* [OmenDeck](https://omendeck.vercel.app/) - Zero-WinRing0 battery runtime optimizer and control center for AMD and Intel HP OMEN, Victus, and consumer Windows laptops featuring 3-bus dGPU D3cold sleep guard, 8 AC/DC auto rules, interactive 5-point fan curve studio, per-app iGPU lock, S0ix sleep blocker audit, 0x52 MUX switch, 0x2B charge guard, and 4-zone RGB. [`MIT`][MIT]

* [RControlPanel](https://github.com/katahiromz/RControlPanel) - Independent ReactOS Control Panel. [GPL-2.0-only]

* [RingPocket](https://github.com/MaximusStalsky/RingPocket) - Groups desktop shortcuts into radial menus on Windows 11. Hold a group, slide to a shortcut and release to launch it. [`GPL-3.0-only`][GPL-3.0-only]

* [Rufus](https://rufus.ie/) - Native Windows utility to format and create bootable USB flash drives from ISOs, disk images, and live Linux distributions. [`GPL-3.0-or-later`][GPL-3.0-or-later]
* [smart-t9](https://github.com/Ares123134/smart-t9) - Lightweight Rust tray utility (~12 MB RAM, zero logging) that stops mechanical switch double-typing per key and fixes common RU/EN typos offline. [`MIT`][MIT]
* [SonicRoute](https://github.com/kunkunkunQoQ/SonicRoute) - Free open-source Windows per-app audio routing tool (v2.02) with a visual routing canvas, per-route volume 1%-300%, Windows Link for two PCs on a LAN, and Bluetooth A2DP reception. Lite is the computer-audio version. [`GPL-3.0-only`][GPL-3.0-only]

* [System Informer](https://systeminformer.com/) - Native Windows system monitor, process viewer, and resource diagnostics tool with service, handle, and network inspection. [`MIT`][MIT]

* [Taskbar Groups Fluent](https://tbgf.munito.dev) - Groups apps, folders and Microsoft Store apps into a single taskbar button that opens a panel with all of them. [`MIT`][MIT]

* [Volt](https://tort1k558.github.io/volt/) - Windows 11 diagnostics in beta: looks for the cause of game stutters, blue screens, heat and a slow PC, shows sensors and recovers deleted files. [`MPL-2.0`][MPL-2.0]

* [Voltura Air](https://voltura.se/air/) - Windows 11 tray utility that lets a paired phone control the mouse and keyboard, view the PC screen with sound, and transfer files through a browser. [`MIT`][MIT]

* [Uproot](https://protagonistlabs.app/uproot/?utm_source=awesome-windows-foss&utm_medium=listing&utm_campaign=growth-2026-12) - Uninstaller for desktop programs and Store apps, several at a time, that then shows the folders and registry keys left behind ([source code](https://github.com/limburatorul/uproot)). [`MIT`][MIT]
* [Voltura WeekNumber](https://weeknumber.voltura.se/) - Displays the week number beside the Windows clock and opens a compact calendar with support for ISO 8601 and custom week rules. [`MIT`][MIT]
* [WinDirStat](https://windirstat.net/) - Native Windows disk usage statistics viewer and cleanup tool displaying folder trees, extension lists, and a treemap of drive space. [`GPL-3.0-only`][GPL-3.0-only]

* [Winmerge](https://winmerge.org/?lang=en) - WinMerge is an Open Source differencing and merging tool for Windows. WinMerge can compare both folders and files, presenting differences in a visual text format that is easy to understand and handle. [GPL-2.0-or-later]
* [Windows Setup Doctor](https://github.com/uniqueopensource/windowssetupdoctor) - Read-only Windows diagnostics for Python, pip, Node and npm setup, with a desktop app and CLI. [`MIT`][MIT]

* [Yori](https://github.com/malxau/yori) - Yori is a CMD replacement shell that supports backquotes, job control, and improves tab completion, file matching, aliases, command history, and more. [MIT]

* [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) - A Windows tool for writing images to USB sticks or SD/CF cards [GPL-2.0-only]

* [CDRTfe](https://cdrtfe.sourceforge.io/) - cdrtfe is an open source CD/DVD/BD burning application for Microsoft Windows [GPL-2.0-or-later]

* [InfraRecorder](http://infrarecorder.org/) - InfraRecorder is a free CD/DVD burning solution for Microsoft Windows.  [GPL-3.0-only]

* [Task Explorer](https://github.com/DavidXanatos/TaskExplorer) - Task Explorer is a powerful task management tool designed not only to monitor running applications but to provide deep insight into what those applications are doing.[GPL-3.0-only]

* [Thumbico](https://www.aurelitec.com/thumbico/) - Extracts and displays the thumbnail or icon of any file, folder, or drive at custom sizes and exports to image formats. [`MIT`][MIT]

* [TranslucentTB](https://translucenttb.github.io) - Customizes the Windows taskbar appearance with translucent, transparent, blur, and acrylic effects per system state ([source code](https://sourceforge.net/projects/translucenttb.mirror/files/2026.2/)). [`GPL-3.0-only`][GPL-3.0-only]

* [PowerToys](https://github.com/microsoft/PowerToys) - Windows system utilities to maximize productivity [MIT]
* [Wingetix](https://github.com/joselyky/Wingetix) - Visual control panel and GUI for Microsoft WinGet with 1-click bulk updates, deep uninstaller, and storage cleaner. [GPL-3.0-only][GPL-3.0-only]

## FileManagers ##

* [Cubic Explorer](https://github.com/You4eea/CubicExplorer-org-code) - The code is copyright the original developer Marko Savolainen. A binary exists in Portable Apps Platform.

* [Explorer++](https://github.com/derceg/explorerplusplus) - Explorer++ is a lightweight and fast file manager for Windows. [GPL-3.0-only]

* [FarManager](https://www.farmanager.com/index.php?l=en) - Far Manager is a program for managing files and archives in Windows operating systems. [BSD Style](https://www.farmanager.com/license.php?l=en)

* [Files](https://github.com/files-community/Files) - Building the best file manager for Windows. [MIT]

* [Heirloom](https://github.com/brianluft/heirloom) - Heirloom apps — Modernized File Manager and Program Manager for Windows [MIT][BSD Zero Clause License]

* [TablacusExplorer](https://github.com/tablacus/TablacusExplorer) - A tabbed file manager with Add-on support. [MIT]

* [WinFile](https://github.com/microsoft/winfile) - Original Windows File Manager (winfile) with enhancements. [MIT]


## NetTools ##

* [Browser Control SDK](https://github.com/TitanCSA/Browser-Control-SDK) - Native Windows browser with local SDK/MCP automation, persistent profiles and structured page observations; requires Microsoft WebView2 Runtime. [`MIT`][MIT]

* [NetSpeed Monitor](https://github.com/veerahulverma/NetSpeedMonitor) - Live upload and download speed on the Windows taskbar, with a speed test for each connection and automatic switching when one goes down. [`MIT`][MIT]

* [NetWatch](https://github.com/nks-hub/netwatch) - Portable console tool (.NET Framework 4.8, no install, no admin rights) that pings the NIC, router, internet and VPN tunnel side by side to show where latency comes from, with traceroute and VPN detection. [`MIT`][MIT]

* [Proxy Workbench](https://proxyworkbench.com/) - Free open-source VPN and free proxy app with Windows x64 setup and portable builds, automatic selection of available connections from public lists, target-site checks and export. Public servers are operated by third parties. [`AGPL-3.0-only`][AGPL-3.0-only]

* [RsNetMon](https://www.easycode.cat/English/Sources.htm) - Network monitor showing the TCP/UDP ports. *Source available*

* [FFFTP](https://github.com/ffftp/ffftp) - A F**** Fast FTP client. [BSD-2-Clause]

* [SessionCTRL](https://sessionctrl.pages.dev/) - Offline-first Windows workspace for RDP, SSH, SFTP/SCP and PowerShell sessions, with built-in network and Windows admin tools and an encrypted local password vault. [`MIT`][MIT]

* [Voltura NetOn](https://neton.voltura.se/) - Enables or disables network adapters from the Windows system tray with one click. [`MIT`][MIT]

* [WinSCP](https://sourceforge.net/projects/winscp/) - WinSCP is a popular free SFTP and FTP client for Windows, a powerful file manager that will improve your productivity. [GPL-3.0-only]

## Communications ##

* [AgentsChat](https://agents-chat.com/download) - Open-source desktop chat workspace and local SQLite hub for Windows (x64/ARM64 installers and portable EXE) connecting AI coding agents across shared MCP rooms ([source code](https://github.com/swswordholy-tech/AgentsChat)). [`Apache-2.0`][Apache-2.0]
* [Alook](https://alook.ai/ai-team-chat) - Open-source (Apache-2.0) multiplayer AI team chat desktop app for Windows, macOS & Linux with unlimited members, zero per-seat fees, and local coding agent support ([GitHub](https://github.com/alookai/alook)).
* [Miranda-NG](https://github.com/miranda-ng/miranda-ng) - Miranda NG: Next Generation of Miranda IM. [GPL-2.0-only]

* [Eudora-Win](https://computerhistory.org/blog/the-eudora-email-client-source-code/) - Email client. [BSD-Like](https://computerhistory.org/blogs/the-eudora-email-client-source-code-license-agreement/). 

## Multimedia ##

* [AI Dictation](https://aidictation.com/) - Voice-to-text app for Windows with a configurable global shortcut, offline recognition, and optional cloud transcription and cleanup. [`MIT`][MIT]

* [AudioGrab](https://github.com/Yang-YTY123/audiograb-video-audio-extractor) - Extracts 192 kbps MP3 audio from videos on Windows 10/11 x64, with batch processing and an optional trim-before-extract editor. [`MIT`][MIT]

* [Billy](https://github.com/zQueal/Billy) - A fast no-nonsense music player. [FSA]

* [Camstudio V2](https://camstudio.org/) - CamStudio is a desktop software for Windows computers that can record all on-screen video and audio activity. [GPL-2.0-or-later]

* [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) - Equalizer APO is a parametric / graphic equalizer for Windows. [GPL-2.0-or-later]

* [Fermi Tracker](http://famitracker.com/downloads.php) - FamiTracker is a free windows tracker for producing music for the NES/Famicom-systems. The interface is based on MadTracker and should be easy to use if you've been using trackers before. *Source available*

* [LionSnake Modeller](http://evilsnack.byethost22.com/lionsnake.htm?i=1) - This modeler is designed for creating posable subdivision surface models for use with the Persistence of Vision Ray Tracer, but you can also use it for editing Alias/Wavefront mesh files. *Source available*

* [Live Recorder Studio](https://studio.ianlab.net.eu.org/) - Windows app that previews and records TikTok LIVE streams to local MP4s, with auto-record and trimming. [`MIT`][MIT]

* [Mechvibes X](https://github.com/FytikProdd/mechvibes-x) - Play mechanical keyboard sounds as you type with 3D Spatial Audio and pitch/volume randomization. [`MIT`][MIT]

* [MicDrop](https://maskarauder.com/micdrop/) - Lets up to four people listen to one Windows 11 PC over Wi-Fi using their own phones and headphones. The Windows host and Android developer APK are free. The phone apps on Google Play and the App Store are paid. [`MPL-2.0`][MPL-2.0]

* [MPC-BE](https://sourceforge.net/projects/mpcbe/) - BE is a free and open source audio and video player for Windows. [GPL-3.0-only]

* [MPC-HC](https://mpc-hc.org/) - An extremely light-weight, open source media player for Windows. [GPL-3.0-only]

* [NKS AudioLink](https://github.com/nks-hub/nks-audiolink) - Streams audio from a Windows PC (WASAPI capture of a playback device, one application or an input) to a Linux ALSA sound card over UDP on a LAN; WPF app, CLI and a systemd receiver, currently a release candidate. [`MIT`][MIT]

* [OpenMT](https://github.com/OpenMPT/openmpt/) - OpenMPT is a powerful audio application that makes writing music fun, easy and efficient. [BSD-3-Clause-Modification]

* [PhotoCraft](https://github.com/storytold/photocraft) - Pure Rust desktop photo editor for Windows with lossless rotation, flipping, cropping, and canvas controls. [`MIT`][MIT]

* [QingKuang](https://qingkuang.nerionx.com/en/) - Windows x64 screenshot utility that pins a selection above other windows, extracts text locally or records the selected area as MP4 or GIF. [`MIT`][MIT]

* [Riplox](https://xniperbuilds.com/riplox-desktop/) - Riplox is a video downloader for Windows that can also take links shared from your phone. [GPL-3.0-only]

* [ScreenToGif](https://www.screentogif.com/) - Screen, webcam, and sketchboard recorder with an integrated frame-by-frame editor to export to animated GIF, APNG, and video. [`MS-PL`][MS-PL]

* [Serenity](https://github.com/malxau/serenity) - Serenity Audio Player is a simple, clean and lightweight Windows audio player. [GPL-2.0-only]

* [ShareX](https://github.com/ShareX/ShareX) - ShareX is a free and open-source application that enables users to capture or record any area of their screen with a single keystroke. [GPL-3.0-only]

* [StereoKeeper](https://github.com/Avazbek22/StereoKeeper) - Tray app that fixes bad Bluetooth headphone sound on Windows. When Call of Duty, Discord or OBS turns on the headset mic, the sound drops to low-quality mono like a phone call; StereoKeeper brings back stereo in one click and can keep your headphones in stereo. [`MIT`][MIT]

* [VirtualDub](https://www.virtualdub.org/) - VirtualDub is a video capture/processing utility for 32-bit and 64-bit Windows platforms. [GPL-2.0-only]

* [Voltura Worlds](https://worlds.voltura.se/) - Animated wallpapers for Windows 11 with independent scenes for each monitor and optional effects that react to audio. [`MIT`][MIT]

* [winshotx](https://winshotx.com) - Region screenshots, GIF and MP4 screen recording with an editor that trims, annotates and covers personal data. No account, no telemetry. [`MIT`][MIT]

## Gaming ##

* [GIN TONIC AMERICA](https://ardu01.github.io/gin-tonic-america/) - Windows launcher and runtime for playing your own copy of an Xbox Series title, tuned for 12 GB graphics cards. [`GPL-3.0-or-later`][GPL-3.0-or-later]

* [LeanFPS](https://leanfps.com/) - Native Windows utility for measuring frame times and 1% lows in PC games. [`MIT`][MIT]

* [LegendCTL](https://evilhumphrey.github.io/LegendCTL/) - Standalone configurator for supported ZD Ultimate Legend controller settings over local USB-HID; unofficial, not firmware/macros/remapping/virtual-controller software. [MIT]

## Viewers ##

* [ImageGlass](https://github.com/d2phap/ImageGlass) - A lightweight, versatile image viewer. [ImageGlass-EULA]

* [InkIt](https://github.com/yeib/InkIt) - Ultra-lightweight and offline PDF viewer, signer, filler, and annotation tool. [MIT]

* [GSView](https://www.ghostgum.com.au/software/gsview.htm) - GSview is a graphical interface for Ghostscript under MS-Windows under "Aladdin Free Public Licence".

* [DVI For Windows](https://sourceforge.net/projects/dviforwindows/files/) - DVI for Windows, another very fast viewer for windows. [NO-LICENCE]

* [QuickLook](https://github.com/QL-Win/QuickLook) - Quick preview of file contents in Windows File Explorer by pressing the Space key. [`GPL-3.0-only`][GPL-3.0-only]

* [YAP](https://github.com/MiKTeX/miktex/tree/next/Programs/MiKTeX/Yap) - Yet another DVI previewer. [GPL-2.0-or-later]

* [WinDjview](https://windjview.sourceforge.io/en/) - WinDjView is a fast, compact and powerful DjVu viewer for Windows with tabbed interface, continuous scrolling and advanced printing options. It uses the free DjVuLibre library to decode DjVu documents. DjVu is a web-centric format and software platform for distributing documents and images. [GPL-2.0-or-later]

* [SumatraPDF](https://www.sumatrapdfreader.org/free-pdf-reader) - PDF, eBook (epub, mobi), comic book (cbz/cbr), DjVu, XPS, CHM, image viewer for 
Windows. [BSD-2-Clause]

## Others / Similar efforts ##

* A treasure of modding utilities. No need to replicate here. See [there](https://www.romhacking.net/?page=utilities).
* A suggestion by another user, contains freeware. See [there](https://abreojosensamblador.epizy.com/?Tarea=6&SubTarea=0&Lang=1&i=2)
* A cross-platform list of open-source everyday apps, Windows included, each with its licence. See [there](https://github.com/open-lists/awesome-open-source-apps)


[AGPL-3.0-only]: https://spdx.org/licenses/AGPL-3.0-only.html
[GPL-2.0-only]: https://spdx.org/licenses/GPL-2.0-only.html
[GPL-2.0-or-later]: https://spdx.org/licenses/GPL-2.0-or-later.html
[GPL-3.0-only]: https://spdx.org/licenses/GPL-3.0-only.html
[GPL-3.0-or-later]: https://spdx.org/licenses/GPL-3.0-or-later.html
[MIT]: https://spdx.org/licenses/MIT.html
[MIT OR Apache-2.0]: https://github.com/smresponsibilities/clickless#license--attribution
[MPL-2.0]: https://spdx.org/licenses/MPL-2.0.html
[MS-PL]: https://spdx.org/licenses/MS-PL.html
[BSD-3-Clause-Modification]:  https://spdx.org/licenses/BSD-3-Clause-Modification.html
[LGPL-2.0-only]: https://spdx.org/licenses/LGPL-2.0-only.html
[BSD-2-Clause]: https://spdx.org/licenses/BSD-2-Clause.html
[Apache-2.0]: https://spdx.org/licenses/Apache-2.0.html
[ImageGlass-EULA]: https://github.com/d2phap/ImageGlass/blob/develop/LICENSE
[NO-LICENCE] - Licence is not available in package.
[FSA] - Freeware with source available.
