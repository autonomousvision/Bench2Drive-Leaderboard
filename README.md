# Bench2Drive Leaderboard
[Bench2Drive](https://github.com/Thinklab-SJTU/Bench2Drive) is a popular autonomous driving benchmark. Over 100 methods have been tested on Bench2Drive. Papers using the benchmark usually only report a few baselines due to space constraints making it hard to keep an overview over the literature.
To solve this, this repository contains a complete list of all methods that have currently been tested on Bench2Drive.

The results are from Bench2Drive version 0.0.3 and self-reported, copied from the respective publications. 
Methods are sorted by Driving Score (DS).
At the bottom of the table, separated by a line, are privileged methods that use ground truth perception as input.
This leaderboard compares the final performance of entire methods, including data acquisition methods, not just architectures.
Methods vary among many axes: driving dataset used, pre-training strategy, training compute, inference compute, number of parameters, IL/RL, etc.
In particular, many of the current top-performing methods use PDM-Lite or LEAD as expert.

To add a new method please open a pull request. For fixing errors please open a GitHub issue.

[Main.tex](main.tex) contains the leaderboard table as latex with the associated citations in CVPR-style.

Last updated: 11. Dec. 2026

## Results:

| Method                                                                                                                                                         |   DS ↑    |   SR ↑    | Year |  Venue   |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------:|:---------:|:----:|:--------:|
| [AD-MLP](https://arxiv.org/abs/2305.10430)                                                                                                                     |   18.05   |   0.00    | 2023 |    -     |
| [MemoryDrivoR](https://arxiv.org/abs/2608.31029)                                                                                                               |   37.4    |    9.5    | 2026 |    -     |
| [TCP](https://arxiv.org/abs/2206.08129)                                                                                                                        |   40.70   |   15.00   | 2022 | NeurIPS  |
| [ReAL-AD](https://arxiv.org/abs/2507.12499)                                                                                                                    |   41.17   |   11.36   | 2025 |   ICCV   |
| [VAD](https://arxiv.org/abs/2303.12077)                                                                                                                        |   42.35   |   15.00   | 2023 |   ICCV   |
| [SparseDrive](https://arxiv.org/abs/2405.19620)                                                                                                                |   44.54   |   16.71   | 2025 |   ICRA   |
| [GenAD](https://arxiv.org/abs/2403.09630)                                                                                                                      |   44.81   |   15.90   | 2024 |   ECCV   |
| [Dual-AEB](https://arxiv.org/abs/2410.08616)                                                                                                                   |   45.23   |   10.00   | 2025 |   ICRA   |
| [FUMP](https://arxiv.org/abs/2504.12667)                                                                                                                       |   45.67   |   16.36   | 2025 |    -     |
| [FocalAD](https://arxiv.org/abs/2506.11419)                                                                                                                    |   45.77   |   17.30   | 2025 |    -     |
| [UniAD](https://arxiv.org/abs/2212.10156)                                                                                                                      |   45.81   |   16.36   | 2023 |   CVPR   |
| [MomAD](https://arxiv.org/abs/2503.03125)                                                                                                                      |   47.91   |   18.11   | 2025 |   CVPR   |
| [CogAD](https://arxiv.org/abs/2505.21581)                                                                                                                      |   48.30   |   24.00   | 2025 |    -     |
| [AdaptiveAD](https://arxiv.org/abs/2511.13079)                                                                                                                 |   49.47   |   19.23   | 2025 |    -     |
| [CausalVAD](https://arxiv.org/abs/2603.18561)                                                                                                                  |   49.83   |   19.42   | 2026 |   CVPR   |
| [BridgeAD](https://arxiv.org/abs/2503.14182)                                                                                                                   |   50.06   |   22.73   | 2025 |   CVPR   |
| [E³AD](https://arxiv.org/abs/2511.01334)                                                                                                                       |   50.07   |   20.12   | 2025 | NeurIPS  |
| [X-Driver](https://arxiv.org/abs/2505.05098)                                                                                                                   |   51.70   |   18.10   | 2025 |    -     |
| [DiFSD](https://arxiv.org/abs/2409.09777)                                                                                                                      |   52.02   |   21.00   | 2024 |    -     |
| [IRL-VLA-RL](https://openaccess.thecvf.com/content/CVPR2026F/papers/Jiang_IRL-VLA_Vision-Language-Action_Training_via_Reward_World_Model_CVPRF_2026_paper.pdf) |   55.36   |   28.24   | 2026 |  CVPRF   |
| [SpaRC-AD](https://arxiv.org/abs/2508.10567)                                                                                                                   |   55.60   |   30.00   | 2025 | Workshop |
| [SeerDrive](https://arxiv.org/abs/2510.11092)                                                                                                                  |   58.32   |   30.17   | 2025 | NeurIPS  |
| [DrivoR](https://arxiv.org/abs/2601.05083)                                                                                                                     |   61.0    |   30.5    | 2026 |   CVPR   |
| [WoTE](https://arxiv.org/abs/2504.01941)                                                                                                                       |   61.71   |   31.36   | 2025 |   ICCV   |
| [DriveDPO](https://arxiv.org/abs/2509.17940)                                                                                                                   |   62.02   |   30.62   | 2025 | NeurIPS  |
| [ThinkTwice](https://arxiv.org/abs/2305.06242)                                                                                                                 |   62.44   |   31.23   | 2022 |   CVPR   |
| [DriveTransformer-L.](https://arxiv.org/abs/2503.07656)                                                                                                        |   63.46   |   35.01   | 2025 |   ICLR   |
| [ReasonPlan](https://arxiv.org/abs/2503.07656)                                                                                                                 |   64.01   |   34.55   | 2025 |   CoRL   |
| [DriveAdapter](https://arxiv.org/abs/2308.00398)                                                                                                               |   64.22   |   33.08   | 2023 |   ICCV   |
| [VeteranAD](https://arxiv.org/abs/2508.11488)                                                                                                                  |   64.22   |   33.85   | 2025 |    -     |
| [Drive-JEPA](https://arxiv.org/abs/2601.22032)                                                                                                                 |   64.52   |   36.82   | 2026 |    -     |
| [iPad](https://arxiv.org/abs/2505.15111)                                                                                                                       |   65.02   |   35.91   | 2025 |    -     |
| [StuckSolver](https://arxiv.org/abs/2510.26023)                                                                                                                |   65.23   |   36.32   | 2025 |    -     |
| [GEMINUS](https://arxiv.org/abs/2507.14456)                                                                                                                    |   65.39   |   37.73   | 2025 |    -     |
| [HiPro-AD](https://www.mdpi.com/1424-8220/26/1/185)                                                                                                            |   65.48   |   37.31   | 2025 | Sensors  |
| [MindDriver](https://arxiv.org/abs/2602.21952)                                                                                                                 |   65.48   |   39.55   | 2026 |    -     |A
| [VDRive](https://arxiv.org/abs/2510.15446)                                                                                                                     |   66.25   |   50.51   | 2025 |    -     |
| [RAP-ResNet](https://arxiv.org/abs/2510.04333)                                                                                                                 |   66.42   |   37.27   | 2026 |   ICLR   |
| [CAPS](https://arxiv.org/abs/2503.01650)                                                                                                                       |   66.76   |   52.87   | 2025 |    -     |
| [SafeDrive](https://spa-junghokim.github.io/SafeDrive-Page/)                                                                                                   |   66.77   |   42.40   | 2026 |   CVPR   |
| [DriveMamba](https://arxiv.org/abs/2602.13301)                                                                                                                 |   66.82   |   37.73   | 2026 |   ICLR   |
| [SNG](https://zhihua-hua.github.io/NavigationDrive-web/static/NavigationDrive.pdf)                                                                             |   67.17   |   35.90   | 2025 |    -     |
| [Diffusion-Phy](https://www.sciencedirect.com/science/article/pii/S0031320326000245)                                                                           |   67.49   |   36.51   | 2026 |    PR    |
| [DiffAD](https://arxiv.org/abs/2503.12170)                                                                                                                     |   67.92   |   38.64   | 2025 |    -     |
| [OAIAD](https://www.mdpi.com/2075-1702/13/10/965)                                                                                                              |   68.73   |   48.86   | 2025 | Machines |
| [DIVER](https://arxiv.org/abs/2507.04049)                                                                                                                      |   68.90   |   36.75   | 2025 |    -     |
| [SoAD](https://ieeexplore.ieee.org/abstract/document/11516327)                                                                                                 |   70.47   |   41.36   | 2026 |   SMC    |
| [CRAFT](https://arxiv.org/abs/2605.04470)                                                                                                                      |   71.10   |   50.45   | 2026 |    -     |
| [ReCogDrive](https://arxiv.org/abs/2506.08052)                                                                                                                 |   71.36   |   45.45   | 2025 |    -     |
| [Raw2Drive](https://arxiv.org/abs/2505.16394)                                                                                                                  |   71.36   |   50.24   | 2025 | NeurIPS  |
| [TakeAD](https://arxiv.org/abs/2512.17370)                                                                                                                     |   71.39   |   40.83   | 2025 |   RA-L   |
| [VL](https://arxiv.org/abs/2406.01544)                                                                                                                         |   73.29   |   65.44   | 2025 |   ICRA   |
| [Hydra-NeXt](https://arxiv.org/abs/2503.12030)                                                                                                                 |   73.86   |   50.00   | 2025 |   ICCV   |
| [DriveMoE](https://arxiv.org/abs/2505.16278)                                                                                                                   |   74.22   |   48.64   | 2025 |    -     |
| [ETA](https://arxiv.org/abs/2506.07725)                                                                                                                        |   74.33   |   48.33   | 2025 |   ICCV   |
| [GuideFlow](https://arxiv.org/abs/2511.18729)                                                                                                                  |   75.21   |   51.36   | 2025 |    -     |
| [DiffusionDrive-temp](https://arxiv.org/abs/2411.15139)                                                                                                        |   77.68   |   52.72   | 2025 |   CVPR   |
| [ORION](https://arxiv.org/abs/2503.19755)                                                                                                                      |   77.74   |   54.62   | 2025 |   ICCV   |
| [SpaceDrive+](https://arxiv.org/abs/2512.10719)                                                                                                                |   78.02   |   55.11   | 2025 |   CVPR   |
| [MindDrive](https://arxiv.org/abs/2512.13636)                                                                                                                  |   78.04   |   55.09   | 2025 |   CVPR   |
| [PGS](https://openreview.net/forum?id=PZqII8EoFG&referrer=%5Bthe%20profile%20of%20Yi%20Huang%5D(%2Fprofile%3Fid%3D~Yi_Huang20))                                |   78.08   |   48.64   | 2025 | NeurIPS  |
| [Expert-VADv2](https://arxiv.org/abs/2511.11740)                                                                                                               |   78.18   |   58.34   | 2026 |   AAAI   |
| [PerlAD](https://arxiv.org/abs/2603.14908)                                                                                                                     |   78.70   |   57.27   | 2026 |   RA-L   |
| [UniDriveVLA](https://arxiv.org/abs/2604.02190)                                                                                                                |   78.73   |   51.82   | 2026 |    -     |
| [MomADv2](https://arxiv.org/abs/2608.23405)                                                                                                                    |   78.82   |   46.50   | 2026 |    -     |
| [AutoVLA](https://arxiv.org/abs/2506.13757)                                                                                                                    |   78.84   |   57.73   | 2025 | NeurIPS  |
| [VLGA](https://arxiv.org/abs/2606.12396)                                                                                                                       |   79.08   |   52.73   | 2026 |    -     |
| [GaussianFusion](https://arxiv.org/abs/2506.00034)                                                                                                             |   79.10   |   54.40   | 2025 | NeurIPS  |
| [UniDrive-WM](https://arxiv.org/abs/2601.04453)                                                                                                                |   79.22   |   56.36   | 2026 |    -     |
| [DriveStack-VLA](https://arxiv.org/abs/2606.24051)                                                                                                             |   79.49   |   56.36   | 2026 |    -     |
| [Orion-Lite](https://arxiv.org/abs/2604.08266)                                                                                                                 |   80.57   |   55.45   | 2026 |  CVPRW   |
| [Cot4AD-CoT](https://arxiv.org/abs/2511.22532)                                                                                                                 |   81.22   |   55.78   | 2025 |    -     |
| [GeRo](https://arxiv.org/abs/2601.11475)                                                                                                                       |   81.90   |   60.10   | 2026 |    -     |
| [DMW](https://arxiv.org/abs/2603.25740https://arxiv.org/abs/2603.25740)                                                                                        |   82.72   |   71.56   | 2026 |   CVPR   |
| [TFM+void](https://doi.org/10.5324/zpjv0r03)                                                                                                                   |   83.69   |   64.85   | 2025 |   NIK    |
| [Crisp-Drive](https://arxiv.org/abs/2609.03225)                                                                                                                |   84.12   |   63.21   | 2026 |    -     |
| [TF++](https://arxiv.org/abs/2412.09602)                                                                                                                       |   84.21   |   67.27   | 2024 |    -     |
| [SimLingo](https://arxiv.org/abs/2503.09594)                                                                                                                   |   85.07   |   67.27   | 2025 |   CVPR   |
| [R2SE](https://arxiv.org/abs/2506.09800)                                                                                                                       |   86.28   |   69.54   | 2026 |   PAMI   |
| [DeLL](https://arxiv.org/abs/2603.14354)                                                                                                                       |   86.66   |   68.63   | 2026 |    -     |
| [HiP-AD](https://arxiv.org/abs/2503.08612)                                                                                                                     |   86.77   |   69.09   | 2025 |   ICCV   |
| [BridgeDrive](https://arxiv.org/abs/2509.23589)                                                                                                                |   86.87   |   72.27   | 2026 |   ICLR   |
| [DiffRefiner](https://arxiv.org/abs/2511.17150)                                                                                                                |   87.1    |   71.4    | 2025 |    -     |
| [LCS](https://arxiv.org/abs/2608.00237)                                                                                                                        |   87.18   |   71.16   | 2026 |    -     |
| [UniTeD](https://arxiv.org/abs/2606.25736)                                                                                                                     |   87.3    |   70.0    | 2026 |    -     |
| [CaAD](https://arxiv.org/abs/2605.13646)                                                                                                                       |   87.53   |   71.81   | 2026 |    -     |
| [CriticVLA](https://arxiv.org/abs/2604.27366)                                                                                                                  |   88.02   |   73.33   | 2026 |    -     |
| [BevAD](https://arxiv.org/abs/2603.15185)                                                                                                                      |   88.11   |   72.73   | 2026 |  CVPRF   |
| [MAPLE](https://arxiv.org/abs/2605.14201)                                                                                                                      |   88.3    |   70.5    | 2026 |    -     |
| [RaWMPC](https://arxiv.org/abs/2602.23259)                                                                                                                     |   88.31   |   70.48   | 2026 |    -     |
| [DynVLA](https://arxiv.org/abs/2603.11041)                                                                                                                     |   88.34   |   72.73   | 2026 |    -     |
| [KnowVal](https://arxiv.org/abs/2512.20299)                                                                                                                    |   88.42   |   69.03   | 2025 |    -     |
| [DRiF](https://arxiv.org/abs/2609.10377)                                                                                                                       |   88.78   |   75.91   | 2026 |    -     |
| [GraphPilot](https://arxiv.org/abs/2511.11266)                                                                                                                 |   88.89   |   72.73   | 2025 |    -     |
| [VECTOR-DRIVE](https://arxiv.org/abs/2605.08830)                                                                                                               |   88.91   |   71.82   | 2026 |    -     |
| [PersonaDrive](https://arxiv.org/abs/2606.12616)                                                                                                               |   88.95   |   72.29   | 2026 |    -     |
| [AlignDrive](https://arxiv.org/abs/2601.01762)                                                                                                                 |   89.07   |   73.18   | 2026 |    -     |
| [VLADriver-RAG](https://arxiv.org/abs/2605.08133)                                                                                                              |   89.12   |   70.42   | 2026 |    -     |
| [SparseDriveV2](https://arxiv.org/abs/2603.29163)                                                                                                              |   89.15   |   70.00   | 2026 |    -     |
| [AutoMoT](https://arxiv.org/abs/2603.14851)                                                                                                                    |   89.42   |   74.09   | 2026 |   ICML   |
| [TakeVLA](https://arxiv.org/abs/2603.14972)                                                                                                                    |   89.72   |   73.73   | 2026 |    -     |
| [RoG-DAgger](https://arxiv.org/abs/2608.24525)                                                                                                                 |   90.34   |   73.51   | 2026 |    -     |
| [BLUE](https://arxiv.org/abs/2606.08684)                                                                                                                       |   90.58   |   76.18   | 2026 |  EMNLP   |
| [FIVE-VLA](https://arxiv.org/abs/2609.18623)                                                                                                                   |   90.95   |   77.27   | 2026 |    -     |
| [SteerVLA](https://arxiv.org/abs/2602.08440)                                                                                                                   |    91     |     -     | 2026 |    -     |
| [LinkVLA](https://arxiv.org/abs/2603.01441)                                                                                                                    |   91.01   |   74.55   | 2026 |    -     |
| [TFv6](https://arxiv.org/abs/2512.20563)                                                                                                                       |   95.28   |   86.81   | 2026 |   CVPR   |
| [BridgeDrive (LEAD)](https://arxiv.org/abs/2509.23589v4)                                                                                                       |   96.34   |   89.25   | 2026 |   ICLR   |
| [TFv6+ScaleDrive](https://arxiv.org/abs/2611.02853)                                                                                                            |   96.65   |   90.45   | 2026 |    -     |
| [DRIFT](https://arxiv.org/abs/2611.24719)                                                                                                                      |   97.03   |   89.39   | 2026 |    -     |
| [ActionTTT](https://arxiv.org/abs/2612.11112)                                                                                                                      |   97.07   |   89.6   | 2026 |    -     |
| [Pilot 5.5](https://github.com/nicklausroach/pilot55-bench2drive/tree/09637919424ba92eb9e4693dc91b312331a717e4)                                                | **97.85** | **93.86** | 2026 |    -     |
| ---                                                                                                                                                            |    ---    |    ---    | ---  |   ---    |
| *[Think2Drive](https://arxiv.org/abs/2402.16720)*                                                                                                              |  *91.85*  |  *85.41*  | 2024 |   ECCV   |
| *[LEAD](https://arxiv.org/abs/2512.20563)*                                                                                                                     |  *96.78*  |  *96.59*  | 2026 |   CVPR   |
| *[PDM-Lite](https://arxiv.org/abs/2312.14150)*                                                                                                                 |  *97.02*  |  *92.27*  | 2024 |   ECCV   |
