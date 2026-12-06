# Argote local-pro directory feed

Public data files used by the "Find a local pro" search on scoreboardhealth.com, dominiahealth.com and Argote Partner sample sites. This is **not a website** and is not meant to be browsed or indexed.

## Files

- `manifest.json` — version 3 index the new UI loads first (profession list, partner rows, links to the files below).
- `directory.json` — nutrition public-record rows in the earlier compact format, kept so the live Scoreboard UI (published 6 Dec 2026) still works until the new UI is pasted.
- `nutrition-dietitian.json` — same nutrition rows, for the new UI.
- `hair-salon.json` — Florida-licensed cosmetology salons and mobile cosmetology salons (DBPR).
- `barber-shop.json` — Florida-licensed barber shops (DBPR).

## What is in a public-record row

Name, license type, a Florida city area, license status "active", a generic link to the state's verification page, and a source tag (`doh` or `dbpr`). Nothing else: no license numbers, street addresses, phone numbers, or email addresses. People or businesses whose address of record is confidential, and any row whose name looked like an email or phone, are left out.

## Sources and dates

- **Nutrition coach or dietitian:** Florida Department of Health, Division of Medical Quality Assurance, License Verification official CSV export, profession 6101 Dietetics/Nutritionist, practicing licenses. Pulled 6 Dec 2026, 7:59 AM America/New_York. `asOf` is in each JSON file.
- **Hair salon:** Florida DBPR Board of Cosmetology official public-records extract (`COSMETOLOGYLICENSE_1.csv`), occupation codes CE (Cosmetology Salon) and MCS (Mobile Cosmetology Salon), primary status Current or Probation and secondary status Active. Official page: https://www2.myfloridalicense.com/cosmetology/public-records/. File Last-Modified Sat, 05 Dec 2026 11:48:35 UTC; official page stamp 28 Nov 2026. Downloaded 6 Dec 2026.
- **Barber shop:** Florida DBPR Board of Barbers official public-records extract (`lic03bb.csv`), occupation code BS (Barber Shop), same active rule. Official page: https://www2.myfloridalicense.com/barbers/public-records/. File Last-Modified Sat, 05 Dec 2026 11:45:34 UTC; official page stamp 28 Nov 2026. Downloaded 6 Dec 2026.

Other partner-form professions (personal trainer, life coach, skin care or med spa, gym or fitness studio owner, yoga or Pilates instructor, massage therapist, chiropractor, physical therapist, nail salon, wellness spa, recovery studio) are **Argote Partners only** in this feed. Massage therapists, chiropractors and physical therapists are licensed by Florida DOH MQA, but the official bulk download portal requires an account sign-in, so they were not loaded from the box. Nail salon and skin care or med spa have no distinct establishment license in the official DBPR extract.

## Not an endorsement

A listing is not an endorsement or a medical referral, and it does not mean the person or business is an Argote Health Partner unless the row is marked as one. Argote Health does not provide or supervise the services of the professionals listed here. Nobody is paid for a referral or a lead. For medical questions, talk to a licensed clinician.

## Removal or correction

Email **ryan@argotehealth.com**. The person or business is removed (target: within 2 business days) and stays removed on later refreshes.

Refreshed about monthly from the official sources.
