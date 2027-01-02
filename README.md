# SDRReradiationSpectrumAnalyzer

> SDR reradiation measurement project.

## Consolidation

Phase 24 on the M5, 2026-12-30 7:44 AM CT. consolidation phase 24: merged #3 and #4; removed none; worktrees left: none. Master is `40e8b8f1`. `PLAN.md` is on master.

Phase 24 on the M5, 2026-12-30 7:14 AM CT. consolidation phase 24: merged #3; removed none; worktrees left: none. Master is `f4afc5af`. `PLAN.md` is on master.

Phase 24 on the M5, 2026-12-30. This pull request adds `PLAN.md` and the README standard sections. Checkout is `~/SDRReradiationSpectrumAnalyzer`. Master before this branch is `e607b7bb`. GitHub has no `main`; master is this repo's main. The Phase 17 and Phase 16 paragraphs below are retained history; `PLAN.md` is added by this branch. Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `SDRReradiationSpectrumAnalyzer`. Plan: [PLAN.md](PLAN.md).

## Consolidation

Phase 17 on the M5, 2026-12-25 12:42 AM CT. Survivor moved from `~/developer/SDRReradiationSpectrumAnalyzer` to `~/SDRReradiationSpectrumAnalyzer`. Master is `21de785b`. GitHub has no `main`; master is this repo's main. One checkout, no worktrees (L1, L3, L4). `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent. Plan: `~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md`. Status: `~/backups/r3/STATUS-r3.md`.

Phase 16 on the M5, 2026-12-18 6:39 PM CT. Survivor is `~/developer/SDRReradiationSpectrumAnalyzer` on master `92791bd`. GitHub has no `main`; master is this repo's main. One checkout, no worktrees (L1, L3, L4). No lane was removed. `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent. Plan: `~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md`. Status: `~/backups/r3/STATUS-r3.md`.

The applications are in the SDRReradiation\bin folder with debug and release builds for Windows and Linux.

Start the reradiation spectrum analyzer with the launch.bat files for Windows or the launch.sh files for Linux, set the Linux launch files and SDRReradiation to execute by right clicking the file then "Properties->Permissions->Allow executing the file".

To connect a compatible device using GNU Radio first launch the flowgraph GNURadioDeviceFlowgraph.grc (in the "GNURadioDeviceFlowgraph\" folder) and then the launch files.

Run SDRSpectrumAnalyzerOpenGL.exe for these usage instructions and edit the launch files accordingly.

Usage: SDRSpectrumAnalyzerOpenGL [-a] [-m] [-f] [-s] [-e] [-S]
	-a: Automatically detect reradiated frequency ranges
	-m: Scanning Mode [normal, sessions]
	-f: Required frames for sessions
	-s: Start frequency
	-e: End frequency
	-c: Center Frequency (results in Start Frequency = Center Frequency - Bandwidth(sr)/2, End Frequency = Center Frequency + Bandwidth(sr)/2)
	-sr: Sample Rate
	-S: Sound cues for detecting increasing signal strengths	
	-rg: show the averaged previous results graphs using the saved data in the "results\" folder (more data produces brighter lines)	
	
	In Program Keys:
	
	1: Toggle data graph: IQ data, RF Power Or Energy level and visibility
	2: Toggle correlation graph (only for synchronizable devices)
	3: Toggle devices fft graphs' graphics (only for synchronizable devices)
	4: Toggle fft graph graphics (off/2D/3D)
	5: Toggle strength graph graphics (off/2D/3D)
	6: Toggle average fft graph graphics (off/2D/3D)
	7: Toggle average strength graph graphics (off/2D/3D)
	8: Toggle full spectrum range graph graphics (off/2D/3D)
	
	SHIFT 1: Set view to data graph
	SHIFT 2: Set view to correlation graph (only for synchronizable devices)
	SHIFT 3: Toggle view of devices fft graphs or waterfall of FFT (only for synchronizable devices)
	SHIFT 4: Toggle view of fft graph or waterfall of FFT
	SHIFT 5: Set view to strength graph
	SHIFT 6: Toggle view of average fft graph or waterfall of average FFT
	SHIFT 7: Set view to average strength graph
	SHIFT 8: Toggle view of full spectrum range graph or waterfall of spectrum
	SHIFT 9: Toggle the results graphs (Spectrumboard Graph, All Sessions SpectrumRange Graph and the Leaderboard Graph)
	SHIFT S: Set view to current session's strongest reradiated frequencies
	SHIFT L: Set view to leaderBoard for strongest reradiated frequencies of all sessions
	SHIFT C: Set view to all graphs
	
	Center mouse button and mouse moves graphs
	Right mouse button and mouse rotates graphs
	
	Left mouse button and drag on graph selects frequency range and zooms in	
	Right mouse button on graph zooms out
	
	Mouse wheel zooms in/out graphics
	
	n: Record near series data (for non-automated detection)
	f: Record far series data (for non-automated detection)

	l: Toggle Graph Labels
	
	SHIFT N: Clear near series data
	SHIFT F: Clear far series data

	,: Cycle transitions back
	.: Cycle transitions forward
	
	R: Check Reradiated Frequencies. Sets the SDR to the reradiated frequency so that the effect on strength levels of moving nearer and further from the antenna can be determined
	
	<: Cycle reradiated frequencies back
	>: Cycle reradiated frequencies forward
	
	e.g., SDRSpectrumAnalyzerOpenGL.exe -a -s 430000000 -e 470000000


Error messages (linux):
-----------------------

If you get this error message for rtl sdrs in linux:

“Kernel driver is active, or device is claimed by second instance of librtlsdr.

In the first case, please either detach or blacklist the kernel module (dvb_usb_rtl28xxu), or enable automatic detaching at compile time.

usb_claim_interface error -6
Failed to open rtlsdr device #0.”

Then it’s automatically loading the kernel module from the rtl sdr for decoding dvb transmissions, what the rtl sdr was originally designed for. To solve this just blacklist the modules, create a .conf file in /etc/modprobe.d , or use the no-rtl.conf file provided with the code, which contains:

blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830

If you get a ‘"MIT-SCREEN-SAVER" missing on display ":0"’ warining then you need to uncomment #WaylandEnable=false (remove the #) in /etc/gdm3/custom.conf


User Guide
----------

Here's the user guide for the slower, original code system, for ideas on how to use this to detect your resonant, reradiated frequency ranges:

https://drive.google.com/file/d/1GixkhAa6bBUuEGLTBrWXw7OFkZQBzuxV/view?usp=share_link

The original code system is here:

https://github.com/ClintMclean74/SDRSpectrumAnalyzer



Installation Instructions
-------------------------

Skywave linux already has drivers and other applications installed for sdrs, although if using Windows or other Linux versions and if the rtl sdr isn't already working with other applications then you need to also install the rtl sdr dongle according to this guide:

http://www.rtl-sdr.com/tag/zadig/

If you need to buy the dongle I would also recommend

www.rtl-sdr.com


Linux Installation for building code (tested on Ubuntu)
-------------------------------------------------------

Prerequisites:
--------------
Install codeblocks:

sudo add-apt-repository universe

sudo apt update

sudo apt install codeblocks

If g++ command not found error then install gcc compiler:

sudo apt-get update

sudo apt-get upgrade

sudo apt-get install build-essential

Install OpenGL development code, GNU Radio, sdr drivers...etc:

sudo apt-get install libgl-dev

sudo apt-get install libglu1-mesa-dev freeglut3-dev mesa-common-dev

sudo apt-get install libxss-dev

sudo apt-get install gnuradio

sudo apt install gr-osmosdr

sudo apt-get install libusb-1.0-0-dev


Building the Code Instructions:
---------------------------

First make sure that SDRReradiation is the activated project for building, should be in bold (if not right-click SDRReradiation in the Project Manager and select "Activate project"). Then check that Build->Select Target->Debug_Linux64 or Build->Select Target->Release_Linux64 is set. If an error occurs for the Release build then try the Debug Build.

When you first run the program from codeblocks (if you don't rebuild it), it could give a permission denied error, because it's using the previously already generated file in bin/Release_Linux64 or Debug_linux64. These files need to have their permissions changed to allow executing (right-click file, properties->permissions->Allow executing file as program), although when you rebuild them these permissions should be automatically set. If you want to run these files from the command line or file manager then you need to also set these permissions for the launch.sh files (edit these files for frequency range and other settings).



Additional Information
----------------------

You should also read this research paper/thesis for more details on how to use the sdr spectrum analyzer and how I detected reradiated frequency ranges that could be used to cause biological effects:

https://drive.google.com/file/d/1Kyl0xJq4ndh9y6mQPjucHfqSpRKAETyK/view?usp=share_link


The code uses librtlsdr library code to transfer data from the device:

https://github.com/steve-m/librtlsdr

The description for this project is here:

http://osmocom.org/projects/rtl-sdr/wiki

The libusb library code is also used to communicate with the device using USB:

https://github.com/libusb/libusb

## Status
Lifecycle: active. Plan, current work orders, and pending work: [PLAN.md](PLAN.md). GitHub has no `main`. Default branch is `master`.

## Quickstart
The retained launch instructions above are the documented path. On 2026-12-30, `SDRReradiation/bin/Release_Linux64/launch.sh` failed on this Darwin host with `cannot execute binary file`. The binary is an ELF 64-bit Linux executable. Log: `~/backups/r3/p24-sdrr-launch.txt`. RF use stays RX-only.

```bash
git clone git@github.com:centexmsp/SDRReradiationSpectrumAnalyzer.git ~/SDRReradiationSpectrumAnalyzer
cd ~/SDRReradiationSpectrumAnalyzer/SDRReradiation/bin/Release_Linux64
bash launch.sh
```
The 2026-12-30 Darwin run used that directory, because `launch.sh` executes `./SDRReradiation`.

## Layout
| Path | What lives there |
|---|---|
| SDRReradiation/ | analyzer sources and Linux/Windows binaries |
| GNURadioDeviceFlowgraph/ | GNU Radio flowgraph |
| COPYING | GNU GPL version 2 |
| PLAN.md | plan, work orders, pending work |

## Configuration
Names only: launch arguments `-a`, `-m`, `-f`, `-s`, `-e`, `-c`, `-sr`, `-S`, and `-rg` from the retained usage text. `no-rtl.conf` names the Linux kernel modules to blacklist. Secrets: 1Password CLI per [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100); never in argv or env of staff tools.

## Testing
No test command is declared in this repository. Coverage target: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md#4-testing-standards) section 4. No GitHub Actions workflows are listed. Hosted Actions stay frozen; local merge evidence applies.

## Security
This repository has no `SECURITY.md`. Secret handling follows [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100). RF use stays RX-only.

## Contributing
One checkout at `~/SDRReradiationSpectrumAnalyzer`; no worktrees; one task at a time. Branch from `master`, open a small pull request, and wait for review.

## Standards and rules
- Program SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/README_STANDARD_SSOT.md)
- RF lab: [RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md) section 8
- Rules that bind this repo: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s04), [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10), [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100), [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c89)
- Hub catalog row: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `SDRReradiationSpectrumAnalyzer`

## Related repositories
Upstream fork parent: [ClintMclean74/SDRReradiationSpectrumAnalyzer](https://github.com/ClintMclean74/SDRReradiationSpectrumAnalyzer).

## License
GNU General Public License version 2. See [COPYING](COPYING).

## Maintainers
in81 (owner).

## Docs-lint checklist
- [ ] Purpose line, status, and quickstart (documented Linux launch failed on Darwin on 2026-12-30)
- [x] Layout table, config names only, testing, security, contributing
- [x] Standards and rules block with links
- [x] PLAN.md exists and is linked
- [ ] Related repos link back (upstream link is one-way)
- [x] No secrets

Phase 26 on the M5, 2027-01-01. This pull request adds `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md`. The Linux launch binary was not run. License file is `COPYING`.
