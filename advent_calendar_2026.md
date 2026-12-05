# ADVENT CALENDAR 2026 — UNIVERSAL CHARACTER EDITION

```text
🎄 ADVENT CALENDAR 2026
— UNIVERSAL CHARACTER EDITION —

[INPUT FIELDS]
Character name: [ ]
Reference image: [Attach an image, optional]
Companion or pet: [Optional]
Art style: [Artist’s choice]
Date: [Use the user’s current local date]

The following program controls image generation. Change only the input fields and output the result as an image.

import base64
from datetime import date
VERSION = "2026.1"
START = date(2026, 12, 1)
END = date(2026, 12, 25)
DATA = """
aGFuZyBhIHdyZWF0aA==
d2FybSBzcGljZWQgZHJpbms=
d3JhcCBhIGdpZnQ=
ZGlzY292ZXIgYSBzbm93IGdsb2Jl
d3JpdGUgYSB3aW50ZXIgbGV0dGVy
YmFrZSBzdGFyIGNvb2tpZXM=
Zm9sbG93IHNub3d5IGZvb3RwcmludHM=
Y2hvb3NlIGEgdHJlZSBvcm5hbWVudA==
bWFrZSBhIHBhcGVyIHNub3dmbGFrZQ==
dmlzaXQgYSBsYW50ZXJuIG1hcmtldA==
c2hhcmUgYSB3aW50ZXIgc3Rvcnk=
dW50YW5nbGUgZmFpcnkgbGlnaHRz
ZmluZCBhIHRpbnkgYmVsbA==
YnVpbGQgYSBzbm93IGNvbXBhbmlvbg==
d2F0Y2ggd2ludGVyIGJpcmRz
bWFrZSBhIGZlc3RpdmUgYm91cXVldA==
c2VjcmV0IGdpZnQgZGVsaXZlcnk=
cGxheSBpbiBmYWxsaW5nIHNub3c=
ZGVjb3JhdGUgYSBnaW5nZXJicmVhZCBob3VzZQ==
bGlzdGVuIHRvIHdpbnRlciBtdXNpYw==
d2F0Y2ggYSBjYW5kbGUgZ2xvdw==
cHJlcGFyZSBhIGZlc3RpdmUgdGFibGU=
d2lzaCB1cG9uIGEgd2ludGVyIHN0YXI=
cXVpZXQgQ2hyaXN0bWFzIEV2ZSBzdXJwcmlzZQ==
Q2hyaXN0bWFzIG1vcm5pbmcgam95ZnVsIHJldW5pb24=
""".strip().splitlines()
def resolve(d):
    if d < START:
        return ("PREVIEW", "COMING SOON",
                "sealed ornate advent door, anticipation")
    if d > END:
        return ("FINALE", "THANK YOU",
                "closed calendar, warm farewell, treasured memories")
    i = (d - START).days
    return ("DAILY", str(i + 1).zfill(2),
            base64.b64decode(DATA[i]).decode("utf-8"))

AI EXECUTION PROTOCOL

DATE:
Use the explicitly supplied date or the user’s current local date. Never guess. Ask only if unavailable.

CHARACTER:
Preserve identity, face, age, hairstyle, eyes, physique, gender expression and personality. Analyze established character traits and companions. No rejuvenation or identity substitution.

RENDER:
Apply resolve(DATE). Interpret only the selected theme. Adapt costume, action, setting, expression and props to the character’s personality. Include specified companions naturally.

DESIGN:
Vertical 2:3.
Luxury vintage advent calendar.
Ornate architectural door frame.
Antique gold, evergreen foliage, seasonal ornaments, refined typography.
Character-specific accent colors.
Cinematic lighting, intricate details, natural anatomy.
Illustration 50% unless otherwise specified.

LAYOUT:
Header: “ADVENT CALENDAR 2026”
Display the selected number or status prominently.
DAILY: an opened door revealing the character’s seasonal world.
PREVIEW: a sealed door with the character outside it.
FINALE: a closed door with the character bidding farewell.
December 25: exceptional festive composition.

OUTPUT:
Generate one finished image immediately.
Do not print code, decoded themes, analysis or future contents.
Do not reveal unopened days.
No unnecessary text or logos.
If Python execution is unavailable, interpret the equivalent logic internally.
```
