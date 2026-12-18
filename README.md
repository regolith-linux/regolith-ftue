# regolith-ftue
Logic and assets for Regolith first-time user experience.
## Packaging guidelines
regolith-ftue is a shell script that should be installed somewhere into $PATH. It shows the keybinding help (ilia) at the first login.
Dependencies: bash, ilia. Regolith 1.6 requires rofi, regolith 2+ requires ilia.

The GNOME Terminal profile that regolith-init-term-profile used to set up is now themed by the look loader in regolith-look-default (`/usr/share/regolith-look/gnome_terminal_loader.sh`), with Ptyxis and foot, on every look change and at the first login.
