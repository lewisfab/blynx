<h1 align="center">
  <img src="assets/blynx-lockup-color.svg#gh-light-mode-only" alt="Blynx: turn signal and brake controller" width="420">
  <img src="assets/blynx-lockup-color-dark.svg#gh-dark-mode-only" alt="Blynx: turn signal and brake controller" width="420">
</h1>

<h3 align="center">Forget your blinker. Blynx won’t.</h3>

<p align="center">
  <a href="https://lewisfab.github.io/blynx/"><b>Open the setup page</b></a>
  &nbsp;·&nbsp;
  <a href="https://lewisfab.github.io/blynx/?demo"><b>Try the demo</b></a>
  &nbsp;·&nbsp;
  <a href="https://lewisfab.github.io/blynx/#instructions"><b>Instructions</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/lewisfab/blynx/issues/new/choose">Report a problem</a>
</p>

Blynx is a turn signal and brake controller for kit cars and custom motorcycles:
turn signals that cancel themselves by distance (with a wheel-speed sensor) or by time, hazards,
brake lights with a backup circuit, running lights and lamp-out warnings, set up over USB.

**Setup page: https://lewisfab.github.io/blynx/**

**Demo (no controller needed, any browser): https://lewisfab.github.io/blynx/?demo**

**Instructions (wiring, setup and troubleshooting): https://lewisfab.github.io/blynx/#instructions**

The page is one self-contained file (`index.html`): it loads nothing from the internet and talks
to the controller directly over USB-C (Web Serial). You can also save it and open it offline.

## Screenshots

Quick setup walks through the vehicle, switches and lamps one step at a time:

<img src="assets/setup-light.png#gh-light-mode-only" alt="Quick setup, step 1: choose a car or truck, or a motorcycle">
  <img src="assets/setup-dark.png#gh-dark-mode-only" alt="Quick setup, step 1: choose a car or truck, or a motorcycle">

All settings, with the controller's live status beside them:

<img src="assets/settings-light.png#gh-light-mode-only" alt="All settings, with live inputs, outputs and faults">
  <img src="assets/settings-dark.png#gh-dark-mode-only" alt="All settings, with live inputs, outputs and faults">

<p align="center">
  <img src="assets/phone-light.png#gh-light-mode-only" alt="The setup page on a phone" width="300">
  <img src="assets/phone-dark.png#gh-dark-mode-only" alt="The setup page on a phone" width="300">
</p>

The screenshots are taken from the demo.

## Browser support

| Browser | Setup over USB | Instructions |
|---|---|---|
| Chrome or Edge on a Windows, Mac or Linux computer | yes | yes |
| Chrome 148+ on Android, USB-C to USB-C data cable | yes (not yet tested with a board) | yes |
| iPhone and iPad (any browser), Firefox, Safari | no | yes, view only |

## Report a problem

Use **Report a problem** at the bottom of the setup page (or "Still stuck?" at the end of
Troubleshooting in the instructions). It opens a new issue here with a short template and a
Details block already filled in: the page version, the controller's firmware, protocol and
hardware revision and its current faults (if connected), the vehicle type, and your browser and
operating system. It never includes your settings or the controller's serial number. You can
read and edit everything before you submit. You need a free GitHub account.

You can also open an issue directly: https://github.com/lewisfab/blynx/issues/new/choose
("Report a problem").

This repository holds only the published page; it is updated from the project's private
repository.

The controller's bootloader is a modified Optiboot (GPL-2); its source and changes are in [bootloader/](bootloader/).

## License

Copyright (c) 2026 Lewis Fabrication LLC. All rights reserved. You may use the page and save
a copy for your own use with your own Blynx controllers; see [LICENSE](LICENSE).
The controller firmware in the page may be used only with Blynx controllers and may not be
modified or redistributed.
"Blynx" and the Blynx logo are trademarks of Lewis Fabrication LLC.
