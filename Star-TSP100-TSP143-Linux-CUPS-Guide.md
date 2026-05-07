# Star TSP100 / TSP143 on Linux – The Complete Working Guide (2026)

**Tested on:** Ubuntu 24.04 / Linux Mint 22  
**Printers:** Star TSP100ECO, TSP100II, TSP143 (USB)  
**Connection:** USB

---

## Why This Guide Exists

This printer is notoriously difficult on Linux. Raw ESC/POS often "succeeds" but prints nothing. CUPS jobs hang due to AppArmor. Many people give up and buy expensive alternatives.

This guide contains **the exact fixes that work** in 2026.

---

## Quick Start (Most People)

1. Install Star driver
2. Fix AppArmor
3. Use the Python example below

---

## 1. Install Official Star CUPS Driver

```bash
# Download latest from Star Micronics (recommended)
wget https://www.starmicronics.com/support/download/starcupsdrv/starcupsdrv-*.tar.gz
# or search "starcupsdrv linux" on Star website

tar -xzf starcupsdrv-*.tar.gz
cd starcupsdrv-*
sudo ./install.sh
```

Or try the package:
```bash
sudo apt install printer-driver-star
```

Verify filter is installed:
```bash
ls /usr/lib/cups/filter/rastertostar
```

---

## 2. Fix AppArmor (Critical!)

This is the #1 reason jobs hang silently.

```bash
sudo sed -i '/capability net_bind_service,/a\  capability net_admin,' /etc/apparmor.d/usr.sbin.cupsd

sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.cupsd
sudo systemctl restart cups
```

Check it's fixed:
```bash
journalctl -k -f | grep apparmor   # should show no more DENIED
```

---

## 3. Create udev Rule (Recommended)

```bash
sudo tee /etc/udev/rules.d/99-star-tsp100.rules > /dev/null <<EOF
SUBSYSTEM=="usbmisc", ATTRS{idVendor}=="0519", ATTRS{idProduct}=="0003", SYMLINK+="star_tsp100", GROUP="lp", MODE="0660"
EOF

sudo udevadm control --reload-rules && sudo udevadm trigger
```

---

## 4. The Working Python Solution (ReportLab + CUPS)

```python
# star_tsp100_print.py

import os
import subprocess
import tempfile
from reportlab.pdfgen import canvas
from reportlab.lib.pagesizes import letter

QUEUE = "TSP143-(STR_T-001)"   # Change if your queue name is different
WIDTH_MM = 72.0
WIDTH_PT = WIDTH_MM * 2.83465   # mm to points
TOP_DEADZONE_PT = 18

# Paper size options from PPD
PAPER_SIZES = [
    (100, 283), (150, 425), (200, 566), (300, 850), (2000, 5668)
]

def get_media_size(content_height_pt):
    needed = content_height_pt + 40
    for mm, pt in PAPER_SIZES:
        if needed <= pt:
            return f"X{WIDTH_MM:.0f}MMY{mm}MM", pt
    return f"X{WIDTH_MM:.0f}MMY2000MM", 5668


def print_receipt(items):
    # items = list of (text, size, bold, align)
    line_height = 15
    content_h = len(items) * line_height + 30
    media, page_h = get_media_size(content_h)

    with tempfile.NamedTemporaryFile(suffix='.pdf', delete=False) as tmp:
        pdf_path = tmp.name

    c = canvas.Canvas(pdf_path, pagesize=(WIDTH_PT, page_h))
    y = page_h - TOP_DEADZONE_PT

    for text, size, bold, align in items:
        font = "Helvetica-Bold" if bold else "Helvetica"
        c.setFont(font, size)
        if align == "center":
            c.drawCentredString(WIDTH_PT/2, y, text)
        elif align == "right":
            c.drawRightString(WIDTH_PT - 12, y, text)
        else:
            c.drawString(12, y, text)
        y -= line_height

    c.save()

    # Print via CUPS
    subprocess.run([
        "lp", "-d", QUEUE,
        "-o", f"media={media}",
        "-o", "fit-to-page=true",
        pdf_path
    ], check=True)

    os.unlink(pdf_path)

# === EXAMPLE USAGE ===
print_receipt([
    ("ALPHA PAWN SHOP", 14, True, "center"),
    ("414 N Main St, Spearfish, SD", 9, False, "center"),
    ("", 8, False, "left"),
    ("Sale #1042", 9, False, "left"),
    ("05/06/2026   7:30 PM", 9, False, "left"),
    ("─"*32, 9, False, "left"),
    ("Gold Ring", 10, False, "left"),
    ("TOTAL          $125.00", 11, True, "left"),
    ("Cash           $130.00", 9, False, "left"),
    ("Change           $5.00", 9, False, "left"),
    ("", 8, False, "left"),
    ("Thank you for your business!", 9, False, "center"),
])
```

---

## Cash Drawer Kick

```python
def kick_drawer():
    try:
        with open("/dev/star_tsp100", "wb") as f:
            f.write(b'\x1b\x70\x00\x19\x19')  # Standard Star kick command
    except:
        pass
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Job accepted but nothing prints | Check AppArmor, use correct queue with rastertostar |
| "Filter failed" | Reinstall starcupsdrv |
| Wrong paper size / cuts early | Use exact X72MMYxxxMM option |
| Printer disappears | Replug + check udev rule |

---

## Additional Tips

- Always use the PPD queue (`TSP143-(STR_T-001)`), **never** a raw queue.
- Add logo: Use `c.drawImage()` in ReportLab.
- QR codes: Use `qrcode` + `reportlab`.
- Make it a small CLI tool for your pawn shop system.

---

*Last updated: May 2026*  
Tested and working for **Alpha Pawn Shop, Spearfish SD**.

If this guide helped you, please star the repo or leave a comment!
