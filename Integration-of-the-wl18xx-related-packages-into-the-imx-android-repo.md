default aosp integration path mydroid/device/ti/
- default aosp:
  cd mydroid/device/ti
  - git clone git://git.omapzoom.org/platform/hardware/ti/wlan.git
  - git checkout 95400695306cba64700d97bb7e446b3b5e871a37

imx6 integration path mydroid/hardware/ti/
- imx6 aosp:
  cd mydroid/hardware/ti
  - git clone https://github.com/FIC-Release/wlan.git
  - git checkout -b wl1811 fic/wl1811
