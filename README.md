# Printception

A virtual ESC/POS slip / receipt printer for Windows. Anything printed to it (including ESC codes, QR codes,
barcodes and images) is shown on screen as a thermal printer would print it, so slips can be tested without
paper or a real printer.

## Download

**[Download Printception-Setup.exe (latest version)](https://github.com/Madeleine-Erasmus/Printception-Download/releases/latest/download/Printception-Setup.exe)**

Older versions and release notes: [Releases](https://github.com/Madeleine-Erasmus/Printception-Download/releases)

## Install

1. Download `Printception-Setup.exe`.
2. Double-click it. Do **not** use "Run as administrator" (LPT1 has to be mapped for your normal user).
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway** (the installer is not signed).
4. Click **Install** and accept the administrator prompt when Windows asks (it is needed to create the printers).
5. Printception opens when setup finishes and starts with Windows from then on (optional).

**Updating:** download the latest setup and run it again. It replaces the program and repairs the printers;
your saved slips are kept.

**Coming from the old "Slip Viewer"?** The setup removes it (program, shortcuts and the virtualSlip printers) and
moves your saved slips across. In Arch POS, change the Receipt / Credit Note printer to **PrintceptionArch**.

## What gets installed

| Item | Use it for |
|---|---|
| Printer **PrintceptionSlip** | Apps that send raw ESC/POS to a Windows printer |
| Printer **PrintceptionArch** | Arch POS: set the Receipt (and Credit Note) printer to this one |
| Printer **PrintceptionEpson** | Graphical slips (only if the Epson TM driver is installed) |
| Printer **PrintceptionA4** | Full-page A4 documents (Windows 10 / 11) |
| **LPT1** | Apps that write straight to LPT1 |

Jobs show up in the Printception window and are saved in `Documents\Printception\Jobs`.

## Requirements

| Windows | Needs |
|---|---|
| Windows 10 / 11 | Nothing extra. Install the .NET 10 Desktop Runtime for A4 / PDF viewing |
| Windows 8 / 8.1 | Nothing extra |
| Windows 7 SP1 | .NET Framework 4.0 or later (4.8 recommended) |
| Windows XP SP3 / Server 2003 SP2 / Vista | .NET Framework 4.0 and PowerShell 2.0 |

## Uninstall

*Settings → Apps* (or *Control Panel → Programs and Features*) → **Printception** → Uninstall.
This removes the printers, the LPT1 mapping and the program. Saved slips are kept.

## Problems

Setup writes a log to `%TEMP%\Printception-Setup.log`, and the viewer writes errors to
`%TEMP%\Printception-crash.txt`. Send those files along with a description of the problem.
