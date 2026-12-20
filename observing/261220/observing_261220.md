# GALAH 2 — Observing night 261220

[Latest observing files on GitHub](https://github.com/svenbuder/galah2_2df_observing/tree/main/observing/261220)

All times are local (AEDT). `(+1)` indicates the following calendar day.

## 1 Twilight

| Solar altitude | Evening (20 Dec) | Morning (21 Dec) |
|---|---:|---:|
| −12° | 21:08 | 04:53 |
| −18° | 21:45 | 04:17 |

## 2 Observing plan
### 2.1 Primary observing plan

| Slot | Field | Observe | Exp. [min] | ZD ≤ 30° | Max X | SDS |
|---|---|---|---:|---|---:|---|
| 1 | [G2_0453-7215](fld/G2_0453-7215.fld) | 21:10–23:10 | 120 | — | 1.46 | New |
| 2 | [G2_0549-1745](fld/G2_0549-1745.fld) | 23:10–01:10 (+1) | 120 | 22:59–02:55 (+1) | 1.13 | New |
| 3 | [G2_0807-2600](fld/G2_0807-2600.fld) | 01:25 (+1)–03:25 (+1) | 120 | 00:59 (+1)–05:29 (+1) | 1.10 | New |
| 4 | [G2_1153-5030](fld/G2_1153-5030.fld) | 03:40 (+1)–04:50 (+1) | 70 | 04:56 (+1)–09:04 (+1) | 1.34 | 261219 |

### 2.2 Backup fields

| Slot | Field | Programme | Exp. [min] | ZD ≤ 30° | Max X |
|---|---|---|---:|---|---:|
| 1 | [G2_0428-7430](fld/G2_0428-7430.fld) | GALAH2 | 120 | — | 1.46 |
| 2 | [G2_0534-5445](fld/G2_0534-5445.fld) | GALAH2 | 120 | 22:56–02:26 (+1) | 1.14 |
| 3 | [NGC_2477](fld/NGC_2477.fld) | oc | 120 | 00:37 (+1)–05:22 (+1) | 1.07 |
| 4 | [G2_1223-5245](fld/G2_1223-5245.fld) | GALAH2 | 70 | 05:35 (+1)–09:25 (+1) | 1.45 |

This is an ideal observing plan between evening and morning −12° twilight and may need to be adjusted according to actual observing conditions.

Backup fields replace the corresponding primary field. A time offset in brackets indicates a suggested shift relative to the primary observing slot.

— indicates that the field does not enter the 30° zenith distance limit.

Max X refers to the maximum expected airmass during the proposed exposure.
Previous SDS dates refer to planned observations. Check that a valid SDS file exists before reusing it.

## 3  Observing report

**Observers:**


**Weather and general conditions:**


**Fields observed / deviations from plan:**


### Exposure log

| Run | Field | Plate | Exp. [s] | Status | Seeing min [″] | Seeing max [″] | Comment |
|---|---|---|---:|---|---:|---:|---|
| 000X | ? | ? | ? | ? | ? | ? | ? |

**Additional comments / handover:**


## 4 Instructions

### Observing and configuration constraints

- Aim for 120 minutes of science integration per field, unless otherwise specified in the observing plan (we can shorten/extend the exposure time as needed).
- The 2dF robot may only configure fibres when the telescope is within 30° of zenith, whether stationary or tracking.
- Observations may continue beyond 30° zenith distance, but no plate configuration may take place during this time.
- Configure the next field during the current observation when the zenith distance permits.
- The first and last fields may exceed 30° zenith distance if no further plate configuration is required.
- Check the configuration validity and observing conditions. Use the designated backup field where appropriate.

### CONFIGURE settings — required after every restart

**Both clearance values must be increased to 1000 microns.**

1. Open the FLD file in CONFIGURE.
2. In the **AAO Fibre Configuration** window, select **Options → Expert** to activate expert mode.
3. Select **Commands → Allocate** to open the **Allocation** window.
4. Change both **Fibre clearance** and **Button clearance** from 460 to **1000 microns**.
5. Click **OK** to begin the allocation.

**Repeat these clearance changes every time CONFIGURE is restarted.**

### Saving configurations and documenting observations

- Save the actual configurations used for observations in `sds/`.
- Append `_p0.sds` for plate 0 or `_p1.sds` for plate 1 to the field name.
- For example: `G2_0453-6515_p0.sds` or `G2_0453-6515_p1.sds`.
- When reusing an SDS file from a previous night, ensure that it corresponds to the correct plate.
- Record every science exposure, including failed exposures, in the exposure log.
- Record the actual field, plate, run number, exposure time, seeing and any relevant comments.



## 5 Observability and finding charts

### 5.1 Nightly observability

![Nightly observability](figures/observability_261220.png)

### 5.2 Primary fields

#### Slot 1: G2_0453-7215

![G2_0453-7215 finding chart](figures/G2_0453-7215_finding_chart.png)

#### Slot 2: G2_0549-1745

![G2_0549-1745 finding chart](figures/G2_0549-1745_finding_chart.png)

#### Slot 3: G2_0807-2600

![G2_0807-2600 finding chart](figures/G2_0807-2600_finding_chart.png)

#### Slot 4: G2_1153-5030

![G2_1153-5030 finding chart](figures/G2_1153-5030_finding_chart.png)

### 5.3 Backup fields

#### Slot 1: G2_0428-7430

![G2_0428-7430 finding chart](figures/G2_0428-7430_finding_chart.png)

#### Slot 2: G2_0534-5445

![G2_0534-5445 finding chart](figures/G2_0534-5445_finding_chart.png)

#### Slot 3: NGC_2477

![NGC_2477 finding chart](figures/NGC_2477_finding_chart.png)

#### Slot 4: G2_1223-5245

![G2_1223-5245 finding chart](figures/G2_1223-5245_finding_chart.png)
