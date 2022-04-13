The **Custom title formatting codes** are little adaptative values that can add some informations about SMWMTL in the title bar.
![](https://github.com/Kiki79250CoC/SMWMTL/blob/411221161f597c6f2b99daa84183a83f61e44e60/Releases/Images/Wiki/Custom%20text%20formatting%20codes/01%20-%20CustomText.png)

This text can be defined in the App Settings (**Settings > Appearance > Other Appearance Options**)

![](https://github.com/Kiki79250CoC/SMWMTL/blob/95d48f0e37adcd30ca6c27a16a02197ca1cadf61/Releases/Images/Wiki/Custom%20text%20formatting%20codes/02%20-%20Settings.png)

## Codes List
*(Output informations are provided from Releases 2.16 and 2.20 of SMWMTL)*

| Code | Meaning                 | Output                                                  | Available in SMWMTL                 |
|------|-------------------------|---------------------------------------------------------|-------------------------------------|
| $RS  | Release Type            | Stable, Stable LTS, Alpha, Beta, Release Candidate      | 2.1x (Québec)<br />2.2x (Montréal)  |
| $MV  | Major Version           | 2.16                                                    | 2.1x (Québec)<br />2.2x (Montréal)  |
| $BN  | Build Number            | 1201.60                                                 | 2.1x (Québec)<br />2.2x (Montréal)  |
| $CV  | Complete Version        | 2.16.1201.60-rv6bld-01                                  | 2.1x (Québec)<br />2.2x (Montréal)  |
|      |                         |                                                         |                                     |
| $BD  | Build Date Day          | 15                                                      | 2.1x (Québec)                       |
| $BDD | Build Date Day          | 15                                                      | 2.2x (Montréal)                     |
| $BM  | Build Date Month        | 01 (01 for January)                                     | 2.1x (Québec)                       |
| $BDM | Build Date Month        | 01 (01 for January)                                     | 2.2x (Montréal)                     |
| $BY  | Build Date Year         | 2022                                                    | 2.1x (Québec)                       |
| $BDY | Build Date Year         | 2022                                                    | 2.2x (Montréal)                     |
| $BDV | Build Date Verbose      | 15 January 2022                                         | 2.2x (Montréal)                     |
| $CB  | Combined compile date   | 150122                                                  | 2.1x (Québec)                       |
| $BDC | Combined compile date   | 150122                                                  | 2.2x (Montréal)                     |
|      |                         |                                                         |                                     |
| $ABS | App build string        | SMWMTL_Québec_2.16.1201.60_rv6bld-01_x64_150122 (2.16)  | 2.2x (Montréal)                     |
| $CN  | Codename                | Québec                                                  | 2.1x (Québec)<br />2.2x (Montréal)  |

## Example (SMWMTL 2.16)

For this example, the string `($CV $CN - $BD/$BM/$BY) yay!` have been typed in the textbox.

![](https://github.com/Kiki79250CoC/SMWMTL/blob/6e9c8d127f76db57f6091f5d2c988bed84ae3f69/Releases/Images/Wiki/Custom%20text%20formatting%20codes/03%20-%20Writing%20codes.png)

Click "OK" to save settings and when SMWMTL restarts, all the codes are converted to infos described above.
The Title shows `(2.16.1201.60-rv6bld-01 Québec - 15012022) yay!` which is the conversion of codes entered earlier.

![](https://github.com/Kiki79250CoC/SMWMTL/blob/6e9c8d127f76db57f6091f5d2c988bed84ae3f69/Releases/Images/Wiki/Custom%20text%20formatting%20codes/04%20-%20CustomText%20with%20codes.png)

## Example (SMWMTL 2.20)

For this example, the string `$CN $RS ($BDV)` have been typed in the textbox.

![](https://github.com/Kiki79250CoC/SMWMTL/blob/27df3412e4ebab9d5c983d2a5e1178314d222381/Releases/Images/Wiki/Custom%20text%20formatting%20codes/05%20-%202.20%20Formatting.png)

After restarting SMWMTL, the same process happens and all codes are converted to strings like ones mentioned above.

![](https://github.com/Kiki79250CoC/SMWMTL/blob/27df3412e4ebab9d5c983d2a5e1178314d222381/Releases/Images/Wiki/Custom%20text%20formatting%20codes/06%20-%202.20%20CustomText%20with%20codes.png)