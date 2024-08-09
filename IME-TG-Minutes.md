[Back to TG](https://github.com/riscv-admin/integrated-matrix-extension/)

### 2024/08/09 (Next) <a name="20240809"></a>
  * [Slides]()
  * [Video]()
  * Agenda
     * Chair transition announcement and planning
     * [[Steve Wallach] Matrix Accumulators and Memory Systems]()
  * Discussion:
    TBD  

### 2024/07/29 <a name="20240729"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240722-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/nEU6vnZ6FRf8Sz4-Hzl3fpQ5prhLNAN5ASti5ebLgoGCsLieMKB-q9xl_curb9wc.DaX4xtKnBzPaFeei?startTime=1722265452000)
  * Agenda
     * Update on TG schedule
     * [[Guido] Quick overview on IME bounds](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240722-IMETG.pdf)
     * [[Earl Killian] Proposal on IME architecture](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/Earl-Matrix.pdf) 
  * Discussion
    Guido presented two propositions that prove that (a) CI is maximized when m = n; and (b) that the CI is limited by the number of available vector registers assigned as accumulators. Earl presented an engine model aiming at minimizing energy consumption and maximizing the CI. The model does not use vector registers and proposes a new set of ISA accumulator registers to perform matrix multiplication operations. Steve raised the point that since we are discussing a matrix operation engine, we should also pay attention to other matrix operations that are very relevant to HPC workloads.  

### 2024/07/15 <a name="20240715"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240715-IMETG.pdf)
  * Video(TBD)
  * Agenda
     * Update on working groups and TG schedule
     * Revisiting options
     * [[Abel Bernabeu] Updates on Option D](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/option-d%20v1.pdf)
  * Discussion
     * The group discussed the Computational Intensity (CI) scalability. Steven and Greg raised the point that one should consider the memory subsystem constraints. Phillip mentioned that this should not be a concern, given that the TG focus is on the IME ISA definition and that architecture implementation aspects should not be a matter of concern. Greg mentioned that architecture implementation aspects like memory and datapath width would constrain performance and might limit scalability. Erich claimed that even with the current memory subsystem, achieving very high CI (of the order of ~60) is possible for very large VLEIN like 16K. The group agreed that discussing other metrics would be useful. Abel presented updates on Option D. 

### 2024/07/01 <a name="20240701"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/option-d.pdf)
  * [Video](https://zoom.us/rec/share/fZ3WKV6CWfCuqOZGPb9TOQ6hn7-mTRcLEfib9fguB5m-Rhhk460WqprGuSWs3oli.8OxKSckUVUqUcUj_?startTime=1719846098000)
  * Agenda
     * [[Abel Bernabeu] Architectural Option D analysis](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/option-d.pdf).

### 2024/06/17  <a name="20240617"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240617-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/-CCaZPlMGhjDQY0yXN4c79X2cmbz8lZH2Rx5mVnIUI-H6i76vRnDER5yNSMkDKI.CELip6KeKmZP62PG?startTime=1718636643000)
  * Agenda
     * Update on TG schedule
     * [[Unicamp] Notebook Revisiting CI under a datatype glass](https://colab.research.google.com/drive/1TGw2BgNmbv2rLj0cicEssIBN_9Kr-2HS?pli=1&usp=drive_fs)
     * [[Jose Moreira] Analysis of mixed data types in architectural Option C*](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/Option_C_Common_Type_Variant.pdf).

### 2024/06/03  <a name="20240603"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240603-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/Kv8DBj56KvkLYsI3kF0_Uue8JifCCQM2PTMGoKB6kb-V-qH6QmVWZQgBstHxedGa.g88UjCy_ufxOc6Na?startTime=1717427139000)
  * Agenda
     * 
     * [[Jose Moreira] Detailing architectural Option C*](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Presentations/Architectures/Option_C_Common_Type_Variant.pdf)
  * Discussion
     * Jose proposed a variation of Option C (called C*) in which tiles (size lambaˆ2) are encoded into vector registers. It allows the microkernel to load as many matrix tiles as possible depending on the size of the architected vector registers. Tile multiplication takes vector-encoded tiles as operands and performs outer-product multiple-accumulate. Tile loads are controlled using a set of three nesting loops, which use a special instruction to determine the number of ml, nl, and kl elements to load, zeroing the remaining positions of the vector registers. This approach may enable portability across architecture generations. 
     
### 2024/05/20  <a name="20240520"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/Meetings/240520-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/zDpuA7y6GYemXz7E7hJQvx6gNgnCWTLYkbS_o5coFWfCTCx9IISLQTSuA_CGacr5.iYNEDCUi2w19GRvh)
  * Agenda 
    * Update on TG Chair/Vice-chair selection
    * Update on TG schedule
    * Kick-off on matrix data type and geometry configuration
  * Discussion
    * The group roadmap was revisited and updated. 
    * Abel and Greg pointed out that new Matrix CSRs (MCSRs) add new architectural state and do not reuse what is already in RVV. Options would be: (a) adopt larger instructions to enable matrix type/shape encoding; (b) try harder to re-use what is in RVV by, for example, passing type/shape information through scalar registers (Guido's group is working on this). 
    * Jose suggested calling Matrix Operation Shape (ms). Steve suggested generalizing that to any matrix operation. The slides have been updated as suggested. Steve also suggested the possibility that, at execution time, the architecture would assign physical registers to logical registers depending on the number of physical vector registers available. 

### 2024/05/06  <a name="20240506"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/240506-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/mccQJwjjrnR9EZpYAxJ4l3k9NbewAnEth42grRFv-uD8tnMS-3Uq9nPfIHoZXHpH.hpInawZWJRqLe0fr)
  * Agenda
    * Definition of the group's schedule for 2024
    * Update on workgroups definition
    * Update on workloads and benchmarking 
    * [[CN.Ke] Andes presentation on Cache and DRAM metrics]()
    * [[CN.Ke] Cache and DRAM evaluation tool](https://github.com/CN-Ke/IME_Evaluation/blob/main/compute_locality.py)
  * Discussion
    * A schedule for the group's work was proposed and discussed. 
    * Workloads for the architecture evaluation were discussed.  Greg proposed using MLPerf, and the group agreed to use it as a reference for ML workloads. ConvBench and IBM POWER10 ML model profiling will still be available for those interested. As for HPC, GEMM-based OpenBLIS was discussed, and it was agreed that it should also be a reference.
     * Memory access evaluation. CN.Ke extended the work on burst analysis to caches and discussed the impact on the various architectural options. It also proposed a new matrix transpose instruction. 

### 2024/04/22 <a name="20240422"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/240422-IMETG.pdf)
  * Video (TBD)
  * Agenda
    * Revisiting what we have achieved so far
    * Definition of gaps, agenda, and working groups
 
### 2024/04/08  <a name="20240408"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/IME%20Quant%20Eval%20slides%20040824.pdf)
  * [Video](https://zoom.us/rec/share/hy1GkldDOn4dJd9vsPJhbBRVwePk1CIldnDrQkzpRSQmaditjjpuH34vr5nucW8A.9ACkXZ0hztSRT7Ql?startTime=1712589817000)
  * Agenda
    * Greg Favor's considerations of uArch aspects of the IME design.

### 2024/03/25 <a name="20240325"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/MTE%20Portable%20Intrinsics%20IME%20TG%2020240325.pdf)
  * [Video](https://zoom.us/rec/share/Jx5uZ_gkuwwLqMP_L6eN5xlI4Ci0V2YGZaxAarrOKY2VK1H-e2BAPTRc08VJR7W8.YcMpdNQahvang-zK?startTime=1711379017000)
  * Agenda
    * [NEC + BSC Presentation](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/MTE%20Portable%20Intrinsics%20IME%20TG%2020240325.pdf) (cont.)
      * Matrix Tile Extension: Portable ISA For Vector-Integrated Matrix Unit
      * Erich Focht (NEC) and Marc Casas (BSC)

### 2024/03/11 <a name="20240311"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/240311-IMETG.pdf)
  * [Video](https://zoom.us/rec/share/shLW5iukmygL2EwqtYNvfJFcbmSDyvgtpqqHduQf-1wh5-SARXRiqQvWL6-OVPjl.j1W0euyBadoVuG7i)
  * Agenda
    * Chair/Vice-chair selection update 
    * Moving forward on qualitative analysis
      * Computational Intensity
      * Locality evaluation
    * [NEC + BSC Presentation](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/MTE_Portable_Intrinsics_IME_TG_20240311.pdf)
      * Matrix Tile Extension: Portable ISA For Vector-Integrated Matrix Unit
      * Erich Focht (NEC) and Marc Casas (BSC)
 
### 2024/02/26 <a name="20240226"></a>
  * [Slides](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/comparison_A_E.pdf)
  * [Video](https://zoom.us/rec/share/EWYN6tuYisXf09-j92rKWyECKkuRRJJb62VQeWlof9Er2az9ivXr2ExfG5VZ1f16.oNrxZ3iIzscS59yg)
  * Agenda
    * Andes Tech's analysis of Options A-E 
      * [Analysis Program](https://github.com/CN-Ke/IME_Evaluation/tree/main)
    * Strawman for IME Option A [PDF](https://github.com/riscv-admin/integrated-matrix-extension/blob/main/minutes/2024/2024-02-26/Option_A.pdf) (Jose Moreira, IBM)
    * [Article](https://arxiv.org/pdf/2010.14373.pdf) about the analysis of Matrix extensions
    
### 2024/02/12 <a name="20240212"></a>
  * [Slides](https://drive.google.com/file/d/1RC2RZwX8IJctRgNOlq78xojyPoqiF_q5/view?usp=sharing)
  * [Video](https://zoom.us/rec/play/lfSLhI-bvHz8CAIJRsrdWO5ruIsI2He7K4mWk5dbzvmA0hYWJ0pcTrWyTozgfvFrhc-tF0YZSD7MW_68.r_A5vaUV56XfW2cr?canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2F0b5chXLwHwqA9Xreazdb6O2VeZqO9Kf-rynDxsxMwbI3OxEpb1ULAeQNSF3jS6Vn.w3Aq3nZwiOGMyGXp)
  * Agenda
    * Revisiting the IME preliminary options
    * Qualitative vs Quantitative approaches
    * Metrics and workloads 

***
Before the creation of the IME TG, we had a number of meetings at the SIG Vector group that covered material related to the IME architecture. In order to avoid people jumping from one TG to another, we copied those SIG Vector minutes related to IME architecture below.
***

### 2023/12/11 <a name="20231211"></a>
  * [Video](https://drive.google.com/file/d/1c0rhauoXrBlKz92-Cix74e2sV0RQ4F0r/view?usp=drive_link)
  * Agenda
    * Update on status of Integrated Matrix Extensions (IME) Task Group proposal.
    * Thoughts on variants for RISC-V matrix extensions
    * Thoughts on sparsity support for RISC-V matrix extensions

### 2023/11/27 <a name="20231127"></a>
  * [Video](https://drive.google.com/file/d/1Af9TfZFgrcvwtPcvr0LKqhRVkS05a5HW/view?usp=drive_link)
  * Agenda
    * Update on status of Integrated Matrix Facility (IMF) Task Group proposal.
    * Thoughts on variants for RISC-V matrix extensions
    * Thoughts on sparsity support for RISC-V matrix extensions

### 2023/10/30 <a name="20231030"></a>
  * [Slides](https://github.com/riscv-admin/vector/blob/main/minutes/2023/2023-10-30/option-d.pdf)
  * [Video](https://zoom.us/rec/share/9EJCNLg9IVSFIQojhlDhCIoVdtn7eb9miSNdrArYDs5fBs0a4iE3_8QIVp21X0uu.hi7egNn4mTfnSwfY?startTime=1698678129000)
  * Agenda
    * Vote for proposing the creation of the Integrated Matrix Facility (IMF) Task Group
    * Presentation by Abel Bernabeu on Option D for IMF

### 2023/10/16 <a name="20231016"></a>
  * [Slides](https://github.com/riscv-admin/vector/blob/main/minutes/2023/2023-10-16/231016_V_SIG_AMM_rel.pdf)
  * [Video](https://zoom.us/rec/share/wpfWiwdDUwOuQvMYk6-xISeFXP7R24RNxDx1_YRt-pLlXPXJ22Loc5sM4UwV9sZg.P7jho0V0eChMemK_?startTime=1697468598000)
  * Agenda
    * Presentation from AndesTech on their work on matrix extensions

### 2023/10/16 <a name="20231016"></a>
  * [Slides](https://github.com/riscv-admin/vector/tree/main/minutes/2023/2023-10-11/Matrix_2023-OCT-11.pdf)
  * [Video](https://zoom.us/rec/share/I8JOwNXuUMt_mo4w4Jc_OQyyiW7m661AHAZ8RigzI0WfomqcWpiLnh1lShQlOy5N.efRoQP3Hq_tTI1C9?startTime=1696258884000)
  * Agenda
    * Continue overview of possible vector-matrix extension approaches - That is, matrix extensions that only use the current architected vector registers to store matrices; time permitting include comparison with attached matrix facility approach

### 2023/10/11 <a name="20231011"></a>
  * [Slides](https://github.com/riscv-admin/vector/tree/main/minutes/2023/2023-10-11/Matrix_2023-OCT-11.pdf)
  * [Video](https://zoom.us/rec/share/-FxM9kqs8mI0lYF8kMAwaP8AtG_dOz-UZLYXZ1W4kkpUcrGoGxCiVGcbFmQOkpD6.BjPdFBAcP2FJ9Ndw?startTime=1697036608000)
  * Agenda
    * Continue overview of possible vector-matrix extension approaches - That is, matrix extensions that only use the current architected vector registers to store matrices; time permitting include comparison with attached matrix facility approach

### 2023/10/02 <a name="20231002"></a>
  * [Slides](https://github.com/riscv-admin/vector/tree/main/minutes/2023/2023-10-02/Matrix_2023-OCT-02.pdf)
  * Agenda
    * Overview of possible vector-matrix extension approaches - That is, matrix extensions that only use the current architected vector registers to store matrices