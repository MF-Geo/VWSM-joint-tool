# VWSM joint wave prediction and inversion tool

Version 2.7.3 · Windows 10/11, 64-bit · no installation

A stand-alone program that identifies rock joints from stress waves. From a record of the incident and reflected waves at
one section of a bar or rock column, and optionally the transmitted wave beyond the joints, it returns:

- the number of joints;
- their positions and normal stiffnesses, with 95% intervals;
- the parameters of a correction model for attenuation, frequency-dependent joint stiffness and geometric dispersion;
- a verdict on whether the result can be trusted.

It also predicts the reflected and transmitted waves for a given joint set, generates synthetic data sets and scans the
excitation frequency when you plan an experiment.

The method is the virtual wave source method (VWSM). A profile network trained only on simulations (network v4) gives the
starting point. A refinement with the exact, differentiable VWSM recursion then gives the final result. Appendix A of
this paper describes the tool:

> Li, Z., Tang, Y., Li, J., Zhao, J., 2026. A search barrier in identifying multiple rock joints from reflected stress
> waves, and how physics-refined deep learning crosses it. Manuscript submitted for publication.

All tests of the tool use synthetic records, where the true joints are known. The paper ran a one-shot blind test of
this version on 160 new records: 136 of the 137 results that were trusted with calibration specimens were correct. The
tool has not yet been validated on laboratory or field records.

## Download and start

1. Download `VWSM_Inversion_v2.7.3.zip` (75 MB; 168 MB unpacked) from [Releases → v2.7.3](../../releases/tag/v2.7.3).
2. Optionally, check the file. In PowerShell, `(Get-FileHash .\VWSM_Inversion_v2.7.3.zip -Algorithm SHA256).Hash`
   must return `FBE817D8FF078DDF11805144C6826378FBDB3AE62408F4045014500ED53061F2`. The same value is in
   `SHA256SUMS.txt`.
3. Unzip the whole archive. Do not start the program from inside the zip. Keep the folder together, because
   `VWSM_Inversion.exe` needs the `_internal` folder next to it.
4. Double-click `VWSM_Inversion\VWSM_Inversion.exe`. The program is not code-signed, so Windows SmartScreen may show
   "Windows protected your PC" the first time. Click **More info**, then **Run anyway**.

You do not need Python, a GPU or an internet connection. The interface is in Chinese. The
[glossary](#glossary-of-the-interface) below gives the labels in English.

## Contents of the package

```
VWSM_Inversion/
  VWSM_Inversion.exe   the program
  _internal/           Python run-time and libraries (see THIRD_PARTY_NOTICES.txt) and the weights of network v4 (vwsm_net.npz)
  使用说明.txt          user guide in Chinese (written during development; its section numbers refer to an earlier draft of the paper)
  示例数据/             example data (see below)
```

## Quick test

1. On the **③ 反演** (inversion) page, click **生成示例数据…** (generate example data) and choose a folder. The tool
   writes the example data to `vwsm_demo` in that folder. It also sets the material, adds the record `meas.csv` with its
   true joints to the list, and fills in the prediction page.
2. Click **▶ 开始反演** (start inversion). After about a minute, the list shows the number of joints and the verdict.
   Click the row to see the joint table and the plots. Click **评价 (与真值对比)…** (evaluate against the truth) to
   compare the result with the true joints.

The zip contains the same example data in the folder `示例数据` (example data):

| File | Content |
|---|---|
| `meas.csv` | Synthetic record with five joints and 30 dB noise. Columns `t, v_I, v_R, v_T`; 20 ms sampled at 1 μs. `v_T` is the transmitted wave at x_T = 20 m. |
| `truth.json` | The true joints of `meas.csv`: x = 2.9, 5.1, 8.4, 11.0 and 14.6 m; k = 1.6, 0.7, 2.2, 0.9 and 1.3 × 10¹¹ Pa/m. Also the material (E = 50 GPa, ρ = 2650 kg/m³) and the correction model (q = 1/Q = 0.005, β = 0.1, γ = 0.003). |
| `cal1.csv` … `cal4.csv`, `specimens.json` | Four calibration specimens with known joints (one to three each), from the same set-up as `meas.csv`. |

To invert `meas.csv` yourself:

1. Keep E = 50 and **密度** (density) = 2650 at the top of the window.
2. Click **添加数据文件…** (add data files) and select `meas.csv`.
3. Click **▶ 开始反演** (start inversion).

To use the transmitted wave as well, tick **参与反演 (文件第 4 列)** (use in the inversion, 4th column) and set
**测点 x_T [m]** (receiver position) to 20.

To use the calibration specimens:

1. On the **高级: 标定试件** (advanced: calibration specimens) page, click **载入试件清单…** (load specimen list) and
   choose `specimens.json`.
2. Click **▶ 开始标定** (start calibration), then **保存标定文件…** (save calibration file).
3. On the inversion page, select **用标定文件** (use calibration file), click **载入…** (load) to load the saved file,
   and start the inversion.

## Input

- Use one file per test, either CSV or text separated by spaces or tabs. A header row is optional. Lines that start
  with `#` are ignored.
- The columns are `t` [s], `v_I` (incident wave), `v_R` (reflected wave) and optionally `v_T` (transmitted wave). Any
  uniform sampling rate works; the tool resamples to 4 μs.
- `v_I` and `v_R` must refer to the same reference section and share the same time zero. Joint positions are measured
  from this section.
- Any unit works if both columns use the same one: strain, particle velocity or voltage. The tool normalises polarity
  and amplitude.
- The noise estimate needs at least 0.2 ms of record before the incident wave arrives. If your record has less, enter a
  noise-only interval in **噪声窗 [ms]** (noise window), for example `0, 0.8`.
- `v_I` must contain only the incident pulse. The reflection from the far end of the bar must arrive after the end of
  the record, or be cut off.
- Records should be at least 16 ms long for C = 4344 m/s. Scale this by 4344/C.
- Material: E [GPa] and density [kg/m³], which give C = √(E/ρ) and Z = ρC. A 10% error in E shifts the positions by
  about 5%.
- Optional: the bar diameter [mm] and Poisson's ratio. They set the prior for geometric dispersion.
- Calibration specimens are listed in `specimens.json`, as in the example:
  `{"specimens": [{"file": "cal1.csv", "x": [3.1], "k": [1.2e11]}, …]}`. Here x is in m and k in Pa/m. File paths are
  relative to the JSON file. An optional `"noise_window": [0, 0.0008]` is in seconds.
- The truth table for **评价** (evaluation) is a CSV file with the columns `file, x, k`. Here x and k hold
  space-separated values.

## Output

**导出全部结果…** (export all results) writes these files for each record (`xxx` is the name of the record file):

- `xxx_result.json`: all results;
- `xxx_joints.csv`: the joint table, with the columns `index, x_m, x_ci_low, x_ci_high, k_Pa_per_m, k_ci_low, k_ci_high,
  significance, net_p`;
- `xxx_report.txt`: the text report;
- `xxx_result.png`: the plots.

It also writes `summary.csv`, with one line per file. Each line gives the number of joints, the verdict, the residual
ratio, the calibration mode, the correction parameters, and the positions and stiffnesses.

A result is **trusted** (可信) only if every gate passes. The residual ratio of the fit must be ≤ 1.2. With a calibration
file, the calibration residual ratio must also be ≤ 1.2. An **untrusted** result (不可信) is reported with its reason,
and its intervals are not valid.

## Range of application

The tool checks this range and warns when a record falls outside it:

- 1–8 joints;
- positions of about 2–16 m, with spacings ≥ 0.5 m;
- stiffnesses of 5 × 10¹⁰ to 3 × 10¹¹ Pa/m;
- single incident pulses of 1.2–3.5 kHz;
- SNR ≥ 15 dB.

The positions and stiffnesses hold for C = 4344 m/s and Z = 1.15 × 10⁷ kg m⁻² s⁻¹. Positions scale with C/4344, and
stiffnesses with Z/(1.15 × 10⁷).

Run times depend on the mode (Appendix A of the paper). Inverting one record takes a median of 4 s with calibration
specimens and 5 s after batch pooling. In single-record self-calibration, it takes 7 s for one joint and up to 3.5 min
for eight joints.

## Glossary of the interface

| Label | Meaning |
|---|---|
| 材料, E [GPa], 密度 [kg/m³] | Material (preset list), Young's modulus and density. They are at the top of the window and apply to all pages. |
| ① 预测 (正演) | Forward prediction: reflected and transmitted waves for a given incident wave and joint set |
| ② 数据集 | Synthetic data sets |
| ③ 反演 | Inversion |
| ④ 实验设计 | Experimental design: scan of the centre frequency of the incident pulse |
| 高级: 标定试件 | Advanced: calibration specimens |
| 说明 | Help (in Chinese) |
| 添加数据文件… / 移除选中 / 清空 | Add data files / remove selected / clear |
| 生成示例数据… | Generate example data |
| 杆直径 [mm], 泊松比 | Bar diameter and Poisson's ratio (optional) |
| 透射波: 参与反演 (文件第 4 列) | Use the transmitted wave (4th column of the file) in the inversion |
| 测点 x_T [m] | Position of the transmission receiver, measured from the reference section; it must be beyond the last joint |
| 自动 (从数据自身估计, 推荐) | Automatic: the correction model is estimated from the data (recommended) |
| 用标定文件, 载入… | Use a calibration file, load |
| 噪声窗 [ms] | Noise window |
| 候选云补救 | Candidate-cloud recovery when the fit fails (on by default) |
| 同批共用 | Batch pooling: records from the same set-up share the correction model (on by default). Run different set-ups separately. |
| ▶ 开始反演 / 停止 | Start inversion / stop |
| 导出全部结果… | Export all results |
| 载入真值表… / 评价 (与真值对比)… | Load a truth table / evaluate against the truth |
| 文件, 节理数, 结论, 残差比, 耗时 s | File, number of joints, verdict, residual ratio, run time |
| 可信 / 不可信 / 暂定 | Trusted / untrusted / provisional (first pass of batch pooling) |
| x [m], ±95% [m], k [Pa/m], k 下限, k 上限, 显著性 | Position, half-width of its 95% interval, stiffness, lower and upper 95% bounds of the stiffness, significance |
| 用这个反演结果做预测 (对比实测、预测透射波) → | Predict with this result: compare with the measured waves and predict the transmitted wave |
| 载入试件清单… / 保存试件清单… | Load / save the specimen list (`specimens.json`) |
| ▶ 开始标定 | Start calibration (uses the material at the top of the window) |
| 保存标定文件… | Save the calibration file (`calib.json`) |
| ▶ 预测, 载入节理…, 随机生成 | Predict, load joints, generate random joints |
| 导出波形 CSV…, 导出报告…, 送到反演页 → | Export the waves (CSV), export a report, send to the inversion page |
| ▶ 生成, 按材料填训练范围, 测试集送到反演页 → | Generate, fill in the training range for this material, send the test set to the inversion page |
| ▶ 扫描, 导出扫描结果 CSV… | Scan, export the scan (CSV) |

## Not in this repository

The following are available from the corresponding author on reasonable request:

- the research scripts that generate the synthetic records, run the inversions and produce the figures and tables;
- the result files behind the tables and figures of the paper;
- the PyTorch weights of the trained networks;
- the records and per-record outputs of the end-to-end and blind tests;
- the code of the parallel study.

## Citation

Please cite the paper above; the reference will be updated on publication. For the program, please also cite the software
reference in `CITATION.cff` (on GitHub: **Cite this repository**).

## Licence

The authors' own code and data in the program, including the weights of network v4 and the example data, are released
under the MIT Licence; see [`LICENSE`](LICENSE). The third-party components bundled with the program keep their own
licences. `THIRD_PARTY_NOTICES.txt` lists them, with their licence texts.

## Contact

Yaolan Tang (corresponding author), School of Civil Engineering, The University of Sydney, yaolan.tang@sydney.edu.au
