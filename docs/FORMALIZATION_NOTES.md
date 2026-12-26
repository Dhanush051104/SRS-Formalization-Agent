# Formalization Notes

1. Whenever a power-on reset occurs, System Initialization shall [SRS194] perform the following functions.

   The above requirement is read in conjunction with 17th requirement that reads as “System Initialization, from hardware reset to starting of the 50 Hz timer, shall [SRS015] take no longer than 1.5 minutes.”

   - `P := Power On reset occurred`
   - `Initialization Function List = {F_SRS234, F_SRS014, ……. F_SRS199}`
   - `Q25 := (∀ Fn ∈ Initialization Function List, System Initialization performs Fn)`
   - `Gx.P → F(Q25 ^ x >= 0 ^ x < 90000)`

   A time limit of 1.5 minutes is taken as 90000 time points, with each point being spaced at a 1-msec interval.

   Note: Specific sequence missing. Some functions may be executed in parallel; however, if a particular order is required, it is not explicitly specified.

2. As part of System Initialization, the Boot ROM shall [SRS234] be configured to, after completing IBIT, call the manufacturer-supplied VxWorks Board Support Package (BSP) initialization software followed by a call to the FTSS System Initialization software.

   - `Q1 := System initialization configures Boot ROM`
   - `Q2 := System initialization completes IBIT`
   - `Q3 := System initialization calls manufacturer-supplied VxWorks BSP initialization software`
   - `Q4 := System initialization calls FTSS System Initialization software`
   - `(P → FQ1) ^ (Q1 → OP)` `#F stands for “in future” or “eventually” in LTL and O for once in the past`
   - `(Q1 → FQ2) ^ (Q2 → OQ1)`
   - `(Q2 → FQ3) ^ (Q3 → OQ2)`
   - `(Q3 → FQ4) ^ (Q4 → OQ3)`

   Note: Time limits are missing

3. System Initialization shall [SRS014] initiate the watchdog timer.

   - `Q5 := System initialization initiates the watchdog timer`
   - `(P → FQ5) ^ (Q5 → OP)`

4. System Initialization shall [SRS292] enable and reset the processor’s watchdog timer such that, in the absence of a fault, the watchdog timer does not expire and reset the processor..

   - `Q6 := System initialization enables and resets Processor’s watchdog timer`
   - `Q7 := Fault is present`
   - `Q8 := Watchdog timer expires`
   - `Q9 := Processor is reset`
   - `(Q7 → FQ8) ^ (Q8 → OQ7)`
   - `(Q8 → FQ9)` `# Here, the reverse condition is not required, as the processor may be reset due to other reasons as well.`
   - `(P → FQ6) ^ (Q6 → OP)`

   Note: No timing indicated

5. System Initialization shall [SRS008] synchronize the FCP virtual group in the presence of a power on skew of 2.5 seconds.

   - `Q7 := System Initialization synchronizes the FCP virtual group`
   - `T1, T2, T3, T4, and T5 are instances of powering on of the respective FCPs from a common epoch.`
   - `T1x := Max(abs(T1 – T2), abs(T1 – T3), abs(T1 – T4), abs(T1 – T5))`
   - `T2x := Max(abs(T2 – T3), abs(T2 – T4), abs(T2 – T5))`
   - `T3x := Max(abs(T3 – T4), abs(T3 – T5))`
   - `T45 := abs(T4-T5)`
   - `Txy := Max(T1x, T2x, T3x, T45)`
   - `Q8 := (Txy <= 2.5)`
   - `Q8A := Q8 →FQ7` `# Reverse is not required as Q7 may happen even if Q8 is not met`
   - `(P → FQ8A) ^ (Q8A → OP)`

   Timing specified for skew, but not for achieving synchronization.

   Also note: A max skew of 2.5 seconds is assumed and is not explicitly stated.

6. System Initialization shall [SRS010] configure the FCP virtual group to use all available synchronized processors, if at least 3 of the 5 FCRs are active.

   - `Q9 := 3 or more of 5 FCPs are active`
   - `FCPi := ith FCP`
   - `F_A(FCPi) := Function indicates whether FCPi is available`
   - `Fs(FCPi) := Function indicates whether FCPi is synchronized`
   - `Fc(FCPi) := Function indicates whether FCPi is configured to be used in the virtual group`
   - `Q10 := ∀i | i=1..5 (((F_A(FCPi) ^ Fs(FCPi)) → Fc(FCPi))`
   - `P →F(Q9 → XQ10)` `#It is not specified if Q10 should happen ONLY if Q9 is met`

   No timing requirements. No specification about what should happen if Q9 is not met.

7. If any of the FCP processors are not synchronized, System Initialization in the surviving triplex shall [SRS177] attempt to sync with the failed FCP.

   - `Set of Non Synchronized FCPs := { i=1..5 | ~Fs(FCPi)}`
   - `Q11 := Set of Non Synchronized FCPs != Φ (Set of Non synchronized FCPs is not a null set)`
   - `Q12 := System Initialization in the surviving triplex attempts to sync the Set of Non Synchronized FCPs`
   - `P → F(Q11 → Q12)`

   Note: Q12 is very complex and not well defined. Elaboration required.

8. If the failed FCP processor has not synced in 2.5 seconds after the surviving triplex has detected the loss of the FCP, then the surviving triplex shall [SRS178], within 1 second, send a single voted VMEbus reset through the NE to the failed FCP.

   - `Q13 := Surviving triplex has detected loss of an FCP`
   - `Q14 := Failed FCP processor has synced`
   - `Q15 := Surviving triplex sends a single voted VMEbus reset through the NE to the failed FCP`
   - `P → F(x.(Q13 ^ y.(~Q14 ^ x > 2500) → (Q15 ^ y < 1000)))`

9. System Initialization shall [SRS011] align processor state and congruent aligned memory locations. Processor state includes all registers. It also includes those timers used by FTSS.

   - `S1i = {Processor registers of processor i}`
   - `S2i = {Timers used by FTSS by processor i}`
   - `S3i = {Congruent aligned memory locations of processor i}`
   - `Q16 := ∀i,j | i,j=1..5 S1i = S1j, S2i=S2j, S3i=S3j`
   - `P → FQ16`
   - `Q16 → OP`

   Note: Specific elements of S1, S2, and S3 are not indicated in the SRS.

10. The FCP shall [SRS296] configure ICP simplex virtual groups for each channel in the FCP virtual group.

    - `Ficp(FCPi) := Function that returns true if ith FCP is configured with an ICP simplex virtual group`
    - `Q17 := ∀i | i=1..5 Ficp(FCPi)`
    - `P → FQ17`

11. The FCP shall [SRS297] wait up to 15 seconds, after configuring the ICP virtual groups, for communication to start from the ICP. [highlighted in yellow: The application can use this time on the ICP to initialize I/O boards.]

    - `Fcomm(FCPi) := Function returns true if communication starts from the ICP for FCPi`
    - `Q18 := ∀i | i=1..5 (x.Ficp(FCPi) → ((Fcomm(FCPi) ^ x < 1500))`
    - `P → FQ18`

    Note: The part of the requirement statement highlighted in yellow is not relevant to formalization. Also, the words are interpreted as, Communication MUST start within 15 seconds.

12. System Initialization shall [SRS215] call an application initialization function [highlighted in yellow: to allow the application to (at least) create tasks, create communication sockets, initialize the vehicle mode, and initialize memory alignment allowance.]

    - `Q19 := System Initialization calls an application initialization function`
    - `Q20 := Application initialization is complete`
    - `P → (Q19 → FQ20)`

    Note: Timing missing

13. The FCP shall [SRS221], after application initialization is complete, send an FCP Ready Sync message to the ICP

    - `Q21 := FCP sends an FCP Ready Sync message to the ICP`
    - `P → (Q20 → Q21)`

14. The FCP shall [SRS189] wait up to 2.5 seconds (from the sending of the FCP Ready Sync) for the ICP Ready signal. [highlighted in yellow: Note that FTSS will not fail the FCR if this signal is not received within this time. FTSS will wait until the normal ICP presence test fails.]

    - `Q22 := NEFU sends ICP Ready signal (Note, this proposition is partly derived based on SRS243.`
    - `P → x.(Q21 → (Q22 ^ x < 2500)`

15. The FCP shall [SRS243], if the NEFU ICP fails to send its ICP Ready signal, mask out that ICP, but continue to use the NE.

    - `Q23 := Mask out specific ICP`
    - `Q24 := Continue to use the NE`
    - `P → (~Q22 → (Q23 ^ Q24))`

16. System Initialization shall [SRS199], [highlighted in yellow: when all other activities are completed,] start the 50 Hz timer and enable the timer interrupt. [highlighted in cyan: This will allow the interrupt handler to initiate normal activities.]

    Note: The part “when all other activities are completed” is interpreted as all propositions in SRS234, SRS014, SRS292, SRS008, SRS010, SRS177, SRS178, SRS011, SRS296, SRS297, SRS215, SRS221, SRS189, and SRS199 evaluated and hold good.

    Note2: The part highlighted in cyan is vague and cannot be formalized.

    - `Q26 := System Initialization starts the 50 Hz timer`
    - `Q27 := System Initialization enables 50 Hz timer interrupt`
    - `Q25 → F(Q26 ^ Q27)`
    - `(Q26 ^ Q27) → OQ25`

17. The scheduler shall [SRS017] provide an API call to install a task into a rate group. The API call is invoked during system initialization.

18. The scheduler shall [SRS196] support up to 20 tasks per rate group.

19. The scheduler shall [SRS018] provide an API call to install a rate group into a vehicle mode at system initialization.

20. The scheduler shall [SRS197] support up to 3 rate groups per vehicle mode.

21. The scheduler shall [SRS195] support up to 5 vehicle modes.

    Note: All of the above requirements have to be taken together as they are related (perhaps SRS195 to be processed first)

    - `No_of_Modes <= 5` `#Issue: The SRS does not appear to say how the No_of_Modes is decided. It only mentions that it should not exceed 5.`
    - `Q28 := ∀m | m=1..No_of_Modes (Set_Rate_Groups (m) = {})` `# The set of rate groups for a given Vehicle Mode m. This shall be an empty set upon power-on.`
    - `Q29 := The Scheduler provides an API call to install a rate group into a vehicle mode`
    - `FInsertRateGroup(m, rg) := The function that indicates some entity XYZ calls the API provided by the Scheduler to install rate group rg for Mode m.`
    - `Q30 := ∀m | m=1..No_of_Modes (FInsertRateGroup(m, rg) → (rg ∈ Set_of_Rate_Groups (m) ∨ |Set_of_Rate_Groups (m)| = 3)`
    - `(P → FQ28) ^ (Q28 → OP)`
    - `Q29 → Q30`

    Note: How, who, and when the vehicle modes are inserted is not defined in the SRS.

    Note: Which entity calls the API to insert rate groups is not defined in the SRS.

    - `No_Rate_Groups(m) <= 3` `#Issue: No of rate groups of mode m (cannot exceed 3).`
    - `Q31 := ∀m | m=1..No_of_Modes ∀rg | rg=1..No_Rate_Groups(m) (Set_Tasks(m, rg) = {})` `# The set of tasks in the given rate group rg of given mode m is empty. This shall be an empty set upon power-on.`
    - `Q32 := The Scheduler provides an API call to install a task in to a rate group into a vehicle mode`
    - `FInsertTask(m, rg, t) := The function that indicates some entity XYZ calls the API provided by the Scheduler to install task t in rate group rg for Mode m.`
    - `Q33 := ∀m | m=1..No_of_Modes ∀rg | rg=1..No_Rate_Groups(m) (FInsertTask(m, rg, t) → (t ∈ Set_Tasks (m, rg) ∨ |Set_Tasks (m, rg)| = 20)`
    - `(Q30 → FQ31) ^ (Q31 → OQ30)`
    - `Q32 → Q33`
