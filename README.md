# PSP USB DAC Mode (Homebrew EBOOT.PBP)

Standalone PSP homebrew app that displays the **"Sony Media Engine + WM8973G"** USB DAC Mode diagram, loads `usb_dac_kern.prx` safely without touching `vsh.txt`, and lets you toggle a 440 Hz stereo test tone with **`[X]`** or exit with **`[HOME]`**.

## Install on PSP

1. Build via GitHub Actions and download the `psp_uac1_dac_app` artifact.
2. Create folder `ms0:/PSP/GAME/PSP_USB_DAC/` on your Memory Stick.
3. Put **both** `EBOOT.PBP` and `usb_dac_kern.prx` inside `ms0:/PSP/GAME/PSP_USB_DAC/`.
4. Launch **PSP USB DAC Mode** from **Game → Memory Stick** on your PSP.
