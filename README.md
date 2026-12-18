# Aerodrome Planner

**Open the app:** https://panch-wick.github.io/aerodrome-planner/

A web app that gives airport management the **ICAO Annex 14** physical requirements for an aerodrome, starting from its **aerodrome reference code** (e.g. 4E).

## Features
- **Aerodrome reference code** → runway width, shoulders, runway strip, RESA, taxiway widths and separations, OFZ and obstacle limitation surfaces
- **Runway length**: critical aircraft reference field length, corrected for aerodrome elevation, reference temperature and runway slope (ICAO Aerodrome Design Manual, Part 1)
- **Compliance check**: compare an aerodrome's actual dimensions with the requirements (compliant, non-compliant or recommendation only)
- **Printable report**: an Aerodrome Requirements Sheet for management

## Data
Every requirement is stored in one data table, with its Annex 14 paragraph reference and its type (Standard or Recommendation), so values can be updated when ICAO amends Annex 14.

## Disclaimer
For planning support only. Always verify against the current edition of ICAO Annex 14, Volume I, and national regulations.

## Author
Panchani Wickramarachchi
