Teclast/P85T
---------------------------------------------

| Item                      | Description |
|---------------------------|-------------|
| Manufacturer              | Teclast |
| Device                    | P85T (P85T_ROW, A523) |
| Website                   | https://www.teclast.com/zt/P85T/ |
| Vendor driver (Android)   | [gslX680new.ko](modules/gslX680new.ko) |
| Extracted firmware        | [firmware.fw](firmware.fw) |
| Firmware for gslx680-acpi | [silead_ts.fw](silead_ts.fw) |
| Firmware for mainline     | [gsl1680-teclast-p85t.fw](../../linux/silead/gsl1680-teclast-p85t.fw) |
| Display resolution        | 800x1280 |
| Touch panel resolution    | 1152x1792 |
| Touch controller          | GSL1680 |
| Multitouch support        | Yes (5) |
| Finger tracking           | No (software tracking enabled by fwtool) |
| Mirrored horizontally     | Yes |
| Mirrored vertically       | No |
| Axes swapped              | Yes |
| Comments                  | Extracted from Android 13 gslX680new.ko (vermagic 5.15.119). A523 P85T_ROW; later A537/3 GB model not covered. Raw controller coordinates 1792x1152; fwtool -c firmware.fw -1 -m 1680 -w 1152 -h 1792 -t 5 -f xflip,swap,track silead_ts.fw. Mainline DT uses touchscreen-inverted-y + touchscreen-swapped-x-y; install gsl1680-teclast-p85t.fw to /lib/firmware/silead/ and set firmware-name = "gsl1680-teclast-p85t.fw". |
