# Busy week August 2025 
Participants: Maaijke, Jort, Henrik, André, (Cristina, Christian)

## Infield calibraton (Jort, André, Henrik)
### 3C sources
- Jort: 3C34, 3C388
- André: 3C61.1
### Regular sources
- 4C65.1
<img width="9307" height="527" alt="image" src="https://github.com/user-attachments/assets/c82b6eca-c453-48c8-8468-c42bec97f06d" />
<img width="2086" height="1070" alt="image" src="https://github.com/user-attachments/assets/475b97b5-9a91-4fde-9aa4-19c5bc68a856" />


## Ionosphere GNSS Pre-Corrections
Test data sets:
- Good ionosphere: A2255 observation
- Bad ionosphere: ELAIS-N1 2039503
h5parm of calibrator with and without pre-correction
- check CT-fitting

## Wide-field imaging
- final inventory of the dd-cals
- flux density check
- merge solutions
- run wide-field imaging

## Standup Tuesday 26-08
### Ionosphere GNSS Pre-Corrections 
- Ionosphere and GNSS pre-corrections now a usable setting in LiLF (LBAdevel). Usable for calibrator+target. calibrator solutions are also applied to target field (for now). Splitdir still missing.
- (Cristina) checking clock-TEC separation script and compare results to TEC fitting scripts by Jort.

### LBA long baseline calibrator models -> working on 3c196 (Christian)

Small fixes:
- fix polconv.py with new DP3 

### Plan for Today
- Re-run 3C380 with pre-correction (Jort)
- Clock/TEC performance with and without pre-correction, set up automated test (Maaijke)
- Compare 15'' vs. 0.7'' flux of ten dd-cals (Henrik)
- Improve A2255 center facet (Henrik)
- 3C196 model (Christian)


## Mid Week Progress 27-08
#### Ionosphere GNSS pre-correction
<img width="1258" height="246" alt="Screenshot 2025-08-27 at 13 15 27" src="https://github.com/user-attachments/assets/ca8dbd40-c27f-4bb5-a970-922a483bd731" />
<img width="1319" height="331" alt="Screenshot 2025-08-27 at 13 15 36" src="https://github.com/user-attachments/assets/2de54c59-831e-4f78-8f4c-93e54741fe2f" />
<img width="1135" height="279" alt="Screenshot 2025-08-27 at 13 15 46" src="https://github.com/user-attachments/assets/a74a0eec-3c7d-4186-970f-e4543e8149df" />


#### A225 Wide-field imaging
- Wide-field
- Working on (hopefully) last final two facets
- Merged DD-solutions (primary dd-cals, secondary dd-cals, unity sols for infield cal direction)
- Started test widefield imaging with 9 facets
### Plan for the rest of the week

## Standup Thursday 28-08
### Plan for Today

## Standup Friday 29-08
### Plan for Today