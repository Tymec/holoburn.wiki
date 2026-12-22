A drive has to do two things: burn DVD-R at low speed, and give precise timing when it reads, which [calibration](Calibration) depends on. Calibration is the harder part: it needs clean timing.

## Verified

Calibration, burn and a visible hologram, all confirmed.

| Drive | Firmware | Interface | Disc | Calibration | Hologram | Reported by |
|---|---|---|---|---|---|---|
| PIONEER BD-RW BDR-UD03 | 1.14 | USB | Verbatim DVD-R AZO (MCC 03RG20) | ✅ Yes | ✅ Yes | maintainer |

## Reported working

Someone got it working, but the report is missing a step.

| Drive | Firmware | Interface | Disc | Calibration | Hologram | Reported by |
|---|---|---|---|---|---|---|
| HL-DT-ST BD-RE BP60NB10 | 1.02 | USB | Maxell DVD-R 16x (RITEKF1) | ✅ Yes | ✅ Yes | justinraymondpark ([#17](https://github.com/Tymec/holoburn/issues/17)) |
| HL-DT-ST DVDRAM SP80NB80 | RF02 | USB | Verbatim DVD-R Life Series (CMC MAG. AM3) | Not tested | ✅ Yes | netham45 ([#16](https://github.com/Tymec/holoburn/issues/16)) |

- **HL-DT-ST BD-RE BP60NB10**: Calibrated with HoloBurn 1.8.0 on a Steam Deck (SteamOS, rootless Podman, burner on USB); one blank used.
- **HL-DT-ST DVDRAM SP80NB80**: Slim portable drive (sold as LG Slim Portable DVD Writer), used from the Docker image on Windows with the drive attached to WSL through usbipd. Burned with a preset converted from a DiscImageStudio profile, not with a HoloBurn calibration.

## My drive isn't listed

That only means nobody has reported it yet. Test it in this order, so you find a problem before you use up more discs:

1. Connect it and open **Drive & Calibrate**. The drive name and the Media ID of a blank should appear.
2. Run the [calibration wizard](Calibration#run-the-wizard). If **Run Timing** and **Run Geometry** finish without errors, the drive is good.
3. Burn [your first disc](First-Disc) with the new preset.

Calibration fails but burning works? You can still use a built-in preset, with a less sharp result. Or calibrate with a second drive, since the preset belongs to the discs.

Then please send a report, even if it failed. The **Raw Disc-Probe Output** button on **Drive & Calibrate** shows the details the form asks for.

[Send a drive report](https://github.com/Tymec/holoburn/issues/new?template=drive_report.yml)

## CD

Almost every DVD or Blu-ray burner also writes CD-R and CD-RW. The [drive setup](Calibration#set-up-your-drive) shows whether yours does and at which speeds. See [CD-R and CD-RW](Discs#cd-r-and-cd-rw).

## Blu-ray burners

HoloBurn can burn [BD-R](Blu-ray) with a Blu-ray burner.
