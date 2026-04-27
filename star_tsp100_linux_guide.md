# Star TSP100 / TSP143 on Linux — Complete Working Guide

**Platform tested:** Ubuntu 24.04 / Linux Mint 22  
**Printer:** Star TSP100ECO / TSP100II (enumerates as TSP143)  
**Connection:** USB  

---

## The Short Answer

Raw ESC/POS bytes do not work on this printer under Linux, even when the USB
write succeeds without error. The printer requires Star's official CUPS filter
(`rastertostar`). Generate a PDF, submit it through CUPS with the right media
size, and it works perfectly.

---

## Problem 1 — AppArmor Blocks CUPS (Silent Infinite Loop)

### Symptom

Print jobs are accepted by CUPS but never complete. Checking the kernel log
reveals this repeating every 5 seconds:

```
apparmor="DENIED" operation="capable" ... profile="/usr/sbin/cupsd" capname="net_admin"
usblp2: removed
usblp 1-2:1.0: usblp2: USB Bidirectional printer dev ...
```

CUPS needs `net_admin` to manage the bidirectional USB printer connection.
AppArmor denies it, which tears down the `usblp` kernel device, which CUPS
immediately re-adds, which triggers the denial again — forever. Jobs hang
because the USB connection resets before data is delivered.

### Fix

Add `net_admin` to the CUPS AppArmor profile and reload:

```bash
sudo sed -i '/capability net_bind_service,/a\  capability net_admin,' \
    /etc/apparmor.d/usr.sbin.cupsd

sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.cupsd
sudo systemctl restart cups
```

Verify it stopped:

```bash
journalctl -k --since "10 seconds ago" | grep apparmor
# Should be empty
```

---

## Problem 2 — Raw ESC/POS Does Not Print

### Symptom

Writing raw ESC/POS bytes to `/dev/usb/lp*` or via PyUSB returns success
(no error, correct byte count written) but the printer does nothing. The green
power LED is solid, there is paper, the cover is closed.

### Why

The Star TSP100/TSP143 requires Star's proprietary `rastertostar` CUPS filter
to process print data. Raw ESC/POS bytes are accepted into the printer's USB
buffer but are not executed.

### Check what CUPS queues you have

```bash
lpstat -v
```

You will likely see two Star queues:

| Queue | Type | Works? |
|---|---|---|
| `Star_TSP100` | Raw queue, no PPD | **No** |
| `TSP143-(STR_T-001)` | PPD with rastertostar filter | **Yes** |

Verify `rastertostar` is installed:

```bash
ls /usr/lib/cups/filter/rastertostar
```

If it is missing, install the Star CUPS driver:

```bash
sudo apt install printer-driver-star   # may vary by distro
# or download starcupsdrv from Star Micronics website
```

---

## Problem 3 — udev Symlink

Create `/etc/udev/rules.d/99-star-tsp100.rules`:

```
SUBSYSTEM=="usbmisc", ATTRS{idVendor}=="0519", ATTRS{idProduct}=="0003", \
    SYMLINK+="star_tsp100", GROUP="lp", MODE="0660"
```

Reload udev and replug the printer:

```bash
sudo udevadm control --reload-rules
```

---

## The Working Solution — Python + ReportLab + CUPS

### How it works

1. Generate a PDF at **72 mm width** using ReportLab
2. Submit to the `TSP143-(STR_T-001)` CUPS queue with the correct paper size
3. CUPS runs `rastertostar` to convert the PDF to Star raster format
4. Printer prints and cuts

### Paper sizes

The printer uses **80 mm paper** with a **72 mm printable width** (4 mm
borders each side). The PPD media option name format is `X72MMYnnnMM`.

From the PPD (72 mm width options, points = PDF page size):

| Height | PPD name | PDF height (pt) |
|---|---|---|
| 100 mm | `X72MMY100MM` | 283 |
| 150 mm | `X72MMY150MM` | 425 |
| 200 mm | `X72MMY200MM` | 566 |
| 2000 mm | `X72MMY2000MM` | 5668 |

### Top margin

There is a ~6 mm dead zone at the top of each cut. Start drawing content at
least **18 pt from the top** of the PDF or the first line will be cut off.

### Minimal working example

```python
import os, subprocess, tempfile, math
from reportlab.pdfgen import canvas as rl_canvas

CUPS_QUEUE = "TSP143-(STR_T-001)"
W          = 204.0   # 72 mm in PDF points
MARGIN     = 6.0
TOP_MARGIN = 18.0    # dead zone near cut

# PPD paper heights for 72 mm width (mm → PDF points)
_HEIGHTS = [
    (40, 113), (50, 141), (60, 170), (70, 198), (80, 226), (90, 255),
    (100, 283), (110, 311), (120, 340), (130, 368), (140, 396), (150, 425),
    (160, 453), (170, 481), (180, 510), (190, 538), (200, 566), (2000, 5668),
]

def _paper_for(content_pt):
    """Pick smallest media size that fits content_pt + 10 mm feed."""
    needed = content_pt + 30
    for mm, pt in _HEIGHTS:
        if needed <= pt:
            return f"X72MMY{mm}MM", float(pt)
    return "X72MMY2000MM", 5668.0

def print_receipt(lines):
    """Print a list of (text, font_size, bold, align) tuples."""
    LINE_H = 14
    content = TOP_MARGIN + len(lines) * LINE_H + 20
    media, page_h = _paper_for(content)

    with tempfile.NamedTemporaryFile(delete=False, suffix=".pdf") as f:
        path = f.name

    c = rl_canvas.Canvas(path, pagesize=(W, page_h))
    y = page_h - TOP_MARGIN

    for text, size, bold, align in lines:
        font = "Helvetica-Bold" if bold else "Helvetica"
        c.setFont(font, size)
        if align == "center":
            c.drawCentredString(W / 2, y, text)
        elif align == "right":
            c.drawRightString(W - MARGIN, y, text)
        else:
            c.drawString(MARGIN, y, text)
        y -= LINE_H

    c.save()

    subprocess.run(
        ["lp", "-d", CUPS_QUEUE, "-o", f"media={media}", path],
        check=True
    )
    os.unlink(path)


# Example
print_receipt([
    ("ALPHA PAWN SHOP",    13, True,  "center"),
    ("414 N Main St",       9, False, "center"),
    ("Spearfish, SD",       9, False, "center"),
    ("",                    9, False, "left"),
    ("Sale #1042",          9, False, "left"),
    ("04/27/2026  10:30 AM",9, False, "left"),
    ("--------------------------------", 9, False, "left"),
    ("Gold Ring",           9, False, "left"),
    ("TOTAL           $45.00", 11, True, "left"),
    ("Cash            $50.00", 9, False, "left"),
    ("Change           $5.00", 9, False, "left"),
    ("--------------------------------", 9, False, "left"),
    ("Thank you!",           9, False, "center"),
])
```

### Check printer is available

```python
import subprocess

def star_available() -> bool:
    try:
        r = subprocess.run(
            ["lpstat", "-p", "TSP143-(STR_T-001)"],
            capture_output=True, text=True, timeout=2
        )
        return r.returncode == 0 and (
            "idle" in r.stdout or "printing" in r.stdout
        )
    except Exception:
        return False
```

### Cash drawer (DK port on printer)

If your cash drawer is wired to the printer's RJ-11 DK port, the ESC/POS kick
pulse still works via direct write — just not for printing:

```python
def kick_cash_drawer():
    try:
        with open("/dev/star_tsp100", "wb") as f:
            f.write(b"\x1b\x70\x00\x19\x19")
    except OSError:
        pass
```

---

## Summary Checklist

- [ ] AppArmor `net_admin` added to `/etc/apparmor.d/usr.sbin.cupsd`
- [ ] `sudo apparmor_parser -r` and `sudo systemctl restart cups`
- [ ] udev rule creates `/dev/star_tsp100` symlink
- [ ] Use queue `TSP143-(STR_T-001)` — **not** `Star_TSP100`
- [ ] Submit PDFs at 72 mm width with `-o media=X72MMYnnnMM`
- [ ] Start drawing content at `page_height - 18` pt (top dead zone)
- [ ] `rastertostar` filter at `/usr/lib/cups/filter/rastertostar`

---

*Tested April 2026 on Linux Mint 22 (Ubuntu 24.04 base), CUPS 2.4.7,  
Star TSP100ECO/TSP100II (USB VID 0519 PID 0003).*
