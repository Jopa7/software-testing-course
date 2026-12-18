# DB-03 — Mobile navigation overlaps the page content

| Field | Details |
| --- | --- |
| Application | [Demoblaze](https://www.demoblaze.com/) |
| Type | Visual / responsive layout defect |
| Severity | Low (as reported) |
| Priority | Low (as reported) |
| Environment | Google Chrome 144.0.7559.97, DevTools iPhone SE profile |
| Recorded viewport | 375 × 567 px |

## Steps to reproduce

1. Open Demoblaze using the recorded mobile viewport in Chrome DevTools.
2. Navigate to the shopping cart.

## Expected result

The header contains its navigation links without clipping or overlapping the content below.

## Actual result

The header height is insufficient, and the navigation extends beyond it into the next page element.

## Evidence

![Mobile navigation clipped at the header boundary](../screenshots/demoblaze-mobile-header.png)

This is the original mobile screenshot from the assessment. The device was emulated in DevTools, not documented as a physical iPhone. The original exam used the duplicate ID DB_02; it is renamed DB-03 here to distinguish it from the functional cart defect.
