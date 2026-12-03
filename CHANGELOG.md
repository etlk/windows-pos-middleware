# Changelog

Versions here are the app version stamped in `VERSION` / `MiddlewareApp.csproj`.
Release tags on GitHub are produced by the release workflow (see `RELEASE.md`).

## 2.0.3

- **KOT and receipts from one USB printer.** A department (KOT / kitchen) job with no printer of its
  own now prints on the terminal's printer, including a Windows/USB printer. Previously these jobs
  were rejected with "Department printers must use LAN — USB is cashier-only". A department that has
  its own printer (LAN or Windows/USB queue) still uses that one. KOT never opens the cash drawer.

## 2.0.2

- **Label layout:** label text wraps to the label width and shrinks to fit the label height; left
  margin is 2 mm; the label size comes from the job HTML's `@page { size: Wmm Hmm }`.
- **`&nbsp;` handling:** `&nbsp;` runs in the middle of text are kept, so templates can align columns
  (for example the "Product  Qty" column on the 80 mm invoice). `&nbsp;` at the start/end of a line
  and spacer-only lines are trimmed as before.
- **Label builder:** `<head>`/`<title>` is no longer printed as a label line; `&nbsp;` spacer rows keep
  their height (fixed price/date block); "…" becomes "."; TSPL/CPCL output is ASCII-only.

## 2.0.1

- **Label printer support (ZPL / TSPL / CPCL).** Each printer card has a "Printer type" dropdown:
  Receipt (ESC/POS, default), Label · ZPL, Label · TSPL, Label · CPCL. Works over LAN (port 9100) and
  Windows/USB print queues (the queue must accept RAW jobs).
- `print_language` is an optional field on the print config. It is left out of the PATCH body when
  empty, so existing backends see no change. A local copy (`%APPDATA%\CloudPOSMiddleware`) keeps the
  choice if the backend does not store it.
- Receipt printers are unaffected: no language set means the existing ESC/POS path.

## Notes

- The Windows app identifies a USB printer by its **Windows queue name** (`usb_device_name`), not by
  vendor/product ID (these are saved as 0 and never read).
- The receipt bottom feed on Android was cut from 90 mm to 50 mm in Android 2.0.2; Windows never used
  the 90 mm feed (6 blank lines + a 4-line feed before the cut).
