# GALAH 2 — Observing night 261221

[Latest observing files on GitHub](https://github.com/svenbuder/galah2_2df_observing/tree/main/observing/261221)

All times are local (AEDT). `(+1)` indicates the following calendar day.

## 1 Twilight

| Solar altitude | Evening (21 Dec) | Morning (22 Dec) |
|---|---:|---:|
| −12° | 21:09 | 04:54 |
| −18° | 21:46 | 04:17 |

## 2 Observing plan
### 2.1 Primary observing plan

| Slot | Field | Observe | Exp. [min] | ZD ≤ 30° | Max X | SDS |
|---|---|---|---:|---|---:|---|
| 1 | [G2_0539-6145](fld/G2_0539-6145.fld) | 21:10–23:10 | 120 | — | 1.43 | New |
| 2 | [G2_0617-1930](fld/G2_0617-1930.fld) | 23:25–01:25 (+1) | 120 | 23:18–03:23 (+1) | 1.14 | New |
| 3 | [G2_0817-3000](fld/G2_0817-3000.fld) | 01:25 (+1)–03:25 (+1) | 120 | 01:01 (+1)–05:40 (+1) | 1.10 | New |
| 4 | [G2_1223-5245](fld/G2_1223-5245.fld) | 03:40 (+1)–04:50 (+1) | 70 | 05:31 (+1)–09:21 (+1) | 1.44 | New |

### 2.2 Backup fields

| Slot | Field | Programme | Exp. [min] | ZD ≤ 30° | Max X |
|---|---|---|---:|---|---:|
| 1 | [G2_0428-7430](fld/G2_0428-7430.fld) | GALAH2 | 120 | — | 1.46 |
| 2 | [G2_0549-5530](fld/G2_0549-5530.fld) | GALAH2 | 120 | 23:12–02:33 (+1) | 1.14 |
| 3 | [NGC_2477](fld/NGC_2477.fld) | oc | 120 | 00:33 (+1)–05:18 (+1) | 1.06 |
| 4 | [G2_1016-4545](fld/G2_1016-4545.fld) | GALAH2 | 70 | 03:03 (+1)–07:35 (+1) | 1.10 |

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

![Nightly observability](figures/observability_261221.png)

### 5.2 Primary fields

#### Slot 1: G2_0428-7430

![G2_0428-7430 finding chart](figures/G2_0428-7430_finding_chart.png)

#### Slot 2: G2_0617-1930

![G2_0617-1930 finding chart](figures/G2_0617-1930_finding_chart.png)

#### Slot 3: G2_0817-3000

![G2_0817-3000 finding chart](figures/G2_0817-3000_finding_chart.png)

#### Slot 4: G2_1223-5245

![G2_1223-5245 finding chart](figures/G2_1223-5245_finding_chart.png)

### 5.3 Backup fields

#### Slot 1: G2_0539-6145

![G2_0539-6145 finding chart](figures/G2_0539-6145_finding_chart.png)

#### Slot 2: G2_0549-5530

![G2_0549-5530 finding chart](figures/G2_0549-5530_finding_chart.png)

#### Slot 3: NGC_2477

![NGC_2477 finding chart](figures/NGC_2477_finding_chart.png)

#### Slot 4: G2_1016-4545

![G2_1016-4545 finding chart](figures/G2_1016-4545_finding_chart.png)
