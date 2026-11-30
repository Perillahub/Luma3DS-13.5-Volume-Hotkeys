# Unofficial Luma3DS 13.5 Volume Hotkey Edition — experimental

SELECT + physical D-pad Up/Down: +/-5 percentage points. SELECT + Left: mute/unmute. One action per press; release the direction to repeat. Existing Rosalina menu takes precedence. No on-screen indicator. The last nonzero level is remembered until reboot (fallback 50%). Changes use the original codec override and MCU settings save. Games can still receive the keys. Native DS/GBA support is not implemented. Camera shutter can interrupt the original override; pressing a hotkey reapplies it.

## Build
This source archive is not a firmware binary. The supplied GitHub Actions workflow is experimental and has not been executed. Create a repository, upload the extracted contents including hidden .github/workflows/build.yml (using git is recommended), then run Actions > Build Volume Hotkey Edition > Run workflow. Download the artifact if successful. Dependencies follow upstream README; current container packages and firmtool installation may require adjustment. The workflow creates a local v13.5.0 tag for version parsing because source ZIPs lack Git history. Alternatively build with the upstream README toolchain and a local Git tag v13.5.0.

## Test safely
Back up the official SD boot.firm on your PC. Do not install this build to CTRNAND or modify NAND. Only after successful compilation, copy the experimental boot.firm to SD root. Boot, verify Rosalina, enable override at 50%, test each shortcut on HOME Menu, then a native 3DS game. Check 0/100 limits and reboot. If anything fails, power off and restore the official boot.firm using your PC. This source has not been compiled or tested on hardware.
