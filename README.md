# Graha Gochar Calendar

A free, browser-based **Vedic transit calendar, horoscope transit tool and Prashna (Shatpanchashika) tool** for students and practitioners of Jyotisha.

- **Zodiac:** sidereal (nirayana), **Lahiri (Chitrapaksha)** ayanamsha
- **Calendar times:** IST, calculated for New Delhi
- **Calendar range:** 2025–2030
- **Birth charts:** any date from 1800 to 2050, anywhere in the world

**Live site:** https://nikksbuild12.github.io/astro-vedic-gochar/

---

## Features

### Birth Panchang
- The first tab, which opens by default. It shares the birth details with Horoscope transits (enter them once, in either tab).
- **Panchang of the birth** (birth place, local time): vara (sunrise to sunrise), tithi and paksha, nakshatra and pada, yoga, karana, sunrise and sunset, ishta kala in ghati-pala, hora lord, lunar month (amanta and purnimanta, with adhika masa), Shaka and Vikram samvat, Sun and Moon rashi, and the Lahiri ayanamsha.
- **Avakahada** from the Janma nakshatra: nakshatra and rashi lords, Lagna, varna, vashya, yoni, gana, nadi and the name syllable (namakshara).
- **Vimshottari dasha:** balance at birth, all mahadashas with dates, and the mahadasha and antardasha running now (with the antardasha table).

### Transit calendar
- **Rashi entries** for Surya, Budha, Shukra, Mangala, Guru, Shani, Rahu and Ketu, with IST times. Entries made while retrograde are marked ℞.
- **Nakshatra entries** for every graha, with the pada.
- **Vakri / margi stations:** the moment each planet turns retrograde or direct, with its degree and nakshatra.
- **Daily retrograde list** on each calendar day.
- **Chandra (optional):** Moon nakshatra and rashi entries, Purnima ○ and Amavasya ● with exact times, and tithi changes.
- **Day panel:** sunrise in New Delhi, the tithi and Moon nakshatra at sunrise, a North or South Indian chart, and a positions table (rashi, degree, nakshatra and its lord, pada).
- **Views and filters:** Month, List and Year list views; filter by graha and by event type.

### Horoscope transits
- **Birth details:** search any town or city worldwide; latitude, longitude and time zone fill in automatically.
- **Automatic UTC offset for the birth date,** including daylight saving and historical changes (for example, India used UTC+6:30 in 1942–45). You can still overwrite it.
- **Birth time** in 24-hour format with seconds (HH:MM:SS).
- **Birth chart and transit chart side by side,** North Indian (default) or South Indian. Transit houses can be counted from the natal Lagna or the natal Moon.
- **Tara bala and Chandra bala** on the transit date: each transiting planet's tara counted from the Janma nakshatra, and the transit Moon's house from the natal Moon.
- **Animated transits:** press **▶ Play** to move the transit date forward and watch the planets travel through the houses of the birth chart. Choose a step of 1 day, 1 week or 1 month and a speed, or drag the date slider to any date from 2025 to 2030. A planet's row flashes when it changes sign, and the double-transit timeline marker moves with the date.
- **Murti Nirnaya** for every sign change of Jupiter, Saturn, Rahu and Ketu, 2025–2030. The Murti in effect on the chosen date is highlighted.
- **Double transit of Saturn and Jupiter:** activation status of all 12 houses from the Lagna and from the Moon, plus a 2025–2030 timeline of activation periods.
- **Save, Delete and Clear Birth Details.** Signed out, saved horoscopes stay in your browser; signed in (optional, by email link), they sync to your account across devices.

### Prashna — Shatpanchashika
- **Question box and Type of question:** type the question and choose its kind (e.g. lost article, return of a traveller, marriage, rain); the tool gathers the relevant slokas from all Adhyayas.
- **Prashna chart for the moment of the query** at the querent's place (worldwide search, automatic UTC offset); **Now** casts it for the current moment.
- **Factors panel:** Lagna sign classes (movable/fixed/dual, shirshodaya/prishtodaya, biped/quadruped, watery), rising navamsa and drekkana, the Moon's paksha and tithi, benefics and malefics, and an approximate strength order.
- **All 56 slokas** of Shatpanchashika (Prithuyashas, son of Varahamihira) as a consolidated rule set, grouped by the 7 Adhyayas: Hora, Gamanagamana, Jaya-parajaya, Shubhashubha, Pravasi, Nashta, Mishraka.
- Each rule is checked against the chart and marked **Applies**, **Partly**, **Not met**, **Reading**, **Timing** (periods and dates calculated) or **For judgment** (deciding factors shown).
- Views: rules applicable to this chart, all rules with results, or the **Rule book** for study.
- Conventions: benefics are Jupiter, Venus, the waxing Moon, and Mercury unless joined with a malefic; Rahu and Ketu are shown but not used by the rules; Parashari aspects; whole-sign houses counted inclusively.

---

## Methods

### Murti Nirnaya
At a planet's sign change, count the transiting Moon's rashi from the natal Moon's rashi, inclusively (the natal Moon's sign is 1):

| Count from natal Moon | Murti | Indication |
|---|---|---|
| 1, 6, 11 | Swarna (gold) | Best |
| 2, 5, 9 | Rajata (silver) | Good |
| 3, 7, 10 | Tamra (copper) | Middling |
| 4, 8, 12 | Loha (iron) | Weakest |

### Double transit
A house is activated when transiting **Saturn** and transiting **Jupiter** both influence the house **or its lord** by position, aspect or conjunction.
- Saturn aspects the 3rd, 7th and 10th signs from itself; Jupiter the 5th, 7th and 9th; both influence the sign they occupy.
- The Moon sign is treated at par with the Lagna, so both are shown.
- Classically Saturn acts first and Jupiter then completes the activation. The tool marks a house active whenever both influences overlap.

### Counting convention
All house counts are **inclusive**: the reference sign is counted as 1.

---

## Accuracy

Positions are calculated in the browser from published astronomical theories (no Swiss Ephemeris):

- Mercury, Venus, Mars and Earth: JPL Keplerian orbital elements
- Jupiter and Saturn: mean elements with Jupiter–Saturn perturbations
- Sun: Meeus, *Astronomical Algorithms*
- Moon: Meeus, *Astronomical Algorithms* ch. 47, longitude and latitude series
- Rahu/Ketu: **true (osculating) node**, calculated from the Moon's orbit at each moment
- Lagna: from local sidereal time and latitude

Checked against Drik Panchang (Lahiri):

| Body | Typical agreement |
|---|---|
| Moon (nakshatra changes) | 1–2 minutes |
| Sun, Mercury, Venus, Mars, Jupiter | 5–30 minutes |
| Saturn, Rahu/Ketu (true node) | about 1–3 hours |

A test birth chart matched a published horoscope to within about 1′ for the Lagna and planets.

**For muhurta-grade timing, confirm with a full ephemeris** (for example, Swiss Ephemeris or Jagannatha Hora).

---

## Privacy

- **Signed out (the default):** birth details never leave your browser. Saved horoscopes are kept in your browser's local storage on that device only.
- **Signed in (optional):** sign in with an email link to keep saved horoscopes on all your devices. They are stored in your own account with [Supabase](https://supabase.com/), protected so that only you can see or change them. Signing out leaves them in your account; you can delete any of them with **Delete**.
- Only the place name you type is sent to the place-search service, and only while you search.
- No cookies or analytics.

---

## Using it

Open the live site, or download `index.html` and open it in any modern browser. It is a single self-contained file with no installation. Worldwide place search needs an internet connection; without one, the built-in list of about 200 cities and manual latitude/longitude entry still work.

---

## Credits

- Place search: [Open-Meteo](https://open-meteo.com/) geocoding API. Location data based on [GeoNames](https://www.geonames.org/).
- Astronomical methods: Jean Meeus, *Astronomical Algorithms*; E.M. Standish, *Keplerian Elements for Approximate Positions of the Major Planets* (JPL).

---

## Disclaimer

This tool is for study and reference. Astrological interpretation should be done by a qualified Jyotishi, alongside the dasha and the promise of the natal chart.
