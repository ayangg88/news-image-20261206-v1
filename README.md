# The Sunday Ledger — 6 December 2026

![news-image-20261206](https://make.fun/badge/news-image-20261206.svg)
![reward](https://make.fun/badge/news-image-20261206/ayangg88/news-image-20261206-v1/reward.svg)

One clean front page summing up the world's news of **Sunday 6 December 2026**:
masthead, a prominent date line, a full-width lead, a full-width second story,
and the remaining eight stories in two clean columns. Short headline plus one
sentence per story, legible at 300 pixels across.

## The ten stories

1. **FORT HOOD — U.S. Army executes Fort Hood shooter.** Former Army Maj.
   Nidal Hasan, who killed 13 people at Fort Hood in 2009, is executed by
   firing squad at Fort Hood, Texas.
2. **CHINA — Tunnel fire kills 26 in Fujian.** A truck fire in the Jikeng
   tunnel on the Shenyang-Haokou expressway kills 26 people.
3. **PAKISTAN — Gunmen storm Reko Diq mine, 8 dead.** Militants kill eight
   people, including Australian and South African nationals, and seize about
   30 hostages at the copper-gold mine in Balochistan.
4. **WASHINGTON — Trump names Waltz press secretary.** UN Ambassador Mike
   Waltz will become White House press secretary from 1 January 2027.
5. **GULF — U.S. F-16 down near Hormuz.** A U.S. jet crashes near the Strait
   of Hormuz and its pilot is rescued by a drone boat; the U.S. says it struck
   an Iranian mine-laying sea drone.
6. **UKRAINE — MI6: 600,000 Russian troops killed.** Britain's spy chief says
   more than 600,000 Russian troops have been killed in Ukraine.
7. **WASHINGTON — Bolton gets six months.** Former national security adviser
   John Bolton is jailed for six months over classified documents.
8. **MIGRATION — 23 migrants dead off Tunisia.** A boat carrying migrants from
   sub-Saharan Africa sinks off Tunisia's east coast; four children are among
   the dead.
9. **GAZA — Rains flood Gaza tent camps.** Heavy rain floods camps housing
   about 1.4 million displaced Palestinians; aid groups warn of cold and
   disease.
10. **DEFENCE — China tests space missile shield.** Reuters reports China
    tested satellite-based missile interception.

## How it is built

`entry.png` (1024x1024, PNG) is rendered with Pillow from the ten verified
stories and shipped in this repository. `main.py` (Python 3.13, standard
library only) copies it to `/output/entry.png`, deterministically — both runs
write the same bytes. No network is used at run time.

Referral code: `ye9vf8mj`
