# Simulated Swimming IMU and PPG Dataset

This dataset contains nine land-based arm-swing trials that simulate swimming motions and one short capture check. Each recording contains packet-level data from two WT901BLE inertial measurement units (IMUs) and one MKS SPO2-ZS-BLE photoplethysmography (PPG) module. Developers can use the recordings to prototype motion analysis, sensor fusion, or time-series visualizations.

本数据集收录 9 段陆上模拟游泳摆臂试验和 1 段短时采集检查，供开发者测试动作分析、传感器融合和时序数据可视化。每段记录包含两路 IMU 和一路 PPG 数据。两类设备各自通过蓝牙发送数据，记录程序用同一台电脑的时钟标记接收时间。

## Recordings

Files are UTF-8 CSV. Each row represents one received sensor packet. The three sources are interleaved in each file. The release contains 23,331 rows in total. The duration below is the last recorded elapsed time.

| CSV | Trial | Duration (s) | IMU 1 rows | IMU 2 rows | PPG rows |
| --- | --- | ---: | ---: | ---: | ---: |
| [P01_trial_1.csv](P01_trial_1.csv) | Baseline | 121.12 | 1,203 | 1,203 | 113 |
| [P01_trial_2.csv](P01_trial_2.csv) | Staged slowing | 120.86 | 1,201 | 1,200 | 112 |
| [P01_trial_3.csv](P01_trial_3.csv) | Staged slowing | 125.67 | 1,248 | 1,248 | 117 |
| [P02_trial_1.csv](P02_trial_1.csv) | Baseline | 122.53 | 1,217 | 1,216 | 113 |
| [P02_trial_2.csv](P02_trial_2.csv) | Staged slowing | 125.44 | 1,246 | 1,245 | 116 |
| [P02_trial_3.csv](P02_trial_3.csv) | Staged slowing | 122.80 | 1,220 | 1,220 | 113 |
| [P03_trial_1.csv](P03_trial_1.csv) | Baseline | 126.94 | 1,261 | 1,260 | 118 |
| [P03_trial_2.csv](P03_trial_2.csv) | Staged slowing | 121.89 | 1,211 | 1,211 | 113 |
| [P03_trial_3.csv](P03_trial_3.csv) | Staged slowing | 123.16 | 1,224 | 1,224 | 114 |
| [capture_check.csv](capture_check.csv) | Capture check | 11.73 | 117 | 116 | 11 |

The staged trials used planned transitions at 40 and 80 seconds. These times describe the instructions and can be used as reference marks when plotting the data. The three participant codes group repeat trials.

## Data dictionary

| Column | Meaning |
| --- | --- |
| `elapsed_s` | Seconds since recording started, measured on the receiving computer. |
| `source` | Sensor stream, one of `IMU 1`, `IMU 2`, or `PPG`. |
| `sequence` | Packet counter maintained by the capture program for each sensor connection. |
| `ax_g`, `ay_g`, `az_g` | Acceleration along the three IMU axes, in g. |
| `gx_dps`, `gy_dps`, `gz_dps` | Angular velocity along the three IMU axes, in degrees per second. |
| `roll_deg`, `pitch_deg`, `yaw_deg` | IMU orientation angles, in degrees. |
| `heart_rate_bpm` | Pulse rate reported by the PPG module, in beats per minute. |
| `spo2_percent` | Oxygen saturation estimate reported by the PPG module, in percent. |
| `breathing_rate_per_min` | Respiratory rate reported by the PPG module, in breaths per minute. |
| `rr_raw`, `rmssd_raw` | Raw module output bytes. The module specification does not give a unit or scale for these fields. |
| `ppg_wave_00`–`ppg_wave_38` | The 39 PPG waveform values within a packet, in sample order. |

Blank cells mark fields that do not apply to that source. The CSVs preserve the module's zero values. Treat startup zeros in pulse rate, SpO₂, and respiratory rate as unavailable readings. For plots and cross-stream analysis, use host reception time. The Bluetooth packet timing is approximately 9.9 packets per second for each IMU and 0.93 packets per second for PPG. The latter delivers about 36 waveform values per second. Exact device timestamps, within-packet waveform sample times, and hardware synchronization are unavailable.

## Figures

- [Capture check](capture_check_overview.png)
- [Nine-trial IMU roll overview](nine_trials_imu_check.png)
- [Nine-trial pulse rate overview](nine_trials_ppg_check.png)
- [Example baseline trial](P03_trial_1_check.png)

The release uses new trial IDs and relative time. Device names, Bluetooth addresses, absolute timestamps, absolute host clock readings, and raw packet hex are excluded. Measurement values and row order are preserved. The figures were regenerated from the release CSVs.

## License

See [LICENSE.md](LICENSE.md).
