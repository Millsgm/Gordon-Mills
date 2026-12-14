---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-12-13
status: audited
built_with: "Claude"
---
# Marginal Analysis - Model Specification

## Purpose
Determine the seasonal mix of tomatoes, carrots and mesclun that maximizes net profit within land, crop and labor limits. Prices remain constant and labor is charged by hours consumed.

## Inputs - the named contract
C = [Stage 2 case scenario](https://adamwstauffer.github.io/ai-lms/case-perfect-competition-stage2.html); D = derived; I = initial planting strategy. Each row defines a separate named range.

| Name | Value | Unit | Source |
|---|---|---|---|
| SL | 36 | Weeks | C |
| FC | 20,000 | USD/season | C |
| AB | 64 | Beds | C |
| FSAL | 50,000 | USD/season | C |
| WKHRS | 40 | Hours/week | C |
| FFTME | 50% | Percentage | C |
| TSAL | 25,000 | USD/worker/season | C |
| MAXTWRK | 4 | Workers | C |
| FTHRS_Wage | WKHRS * SL | Hours | D |
| FFHRS | FTHRS_Wage * FFTME | Hours | D |
| FHRS_Rate | FSAL / FTHRS_Wage | USD/hour | D |
| TWRKHRS_Per_Season | WKHRS * SL | Hours/worker | D |
| TWRKHRS_Rate | TSAL / TWRKHRS_Per_Season | USD/hour | D |
| MAX_TWRK_Labor | MAXTWRK * TWRKHRS_Per_Season | Hours | D |
| T_avail_FLabor | FFHRS + MAX_TWRK_Labor | Hours | D |
| TOM_BC | 20 | Beds | C |
| CAR_BC | 20 | Beds | C |
| MESC_BC | 30 | Beds | C |
| TOM_PRICE | 8,800 | USD/bed | C |
| CAR_PRICE | 2,094 | USD/bed | C |
| MESC_PRICE | 2,700 | USD/bed | C |
| TOM_HRS | 2.5 | Hours/week/bed | C |
| CAR_HRS | TOM_HRS / 3 | Hours/week/bed | D |
| MESC_HRS | TOM_HRS / 2 | Hours/week/bed | D |
| TOM_FERT_PER_BED | 880 | USD/bed | C |
| CAR_FERT_PER_BED | 440 | USD/bed | C |
| MESC_FERT_PER_BED | 880 | USD/bed | C |
| TOM_DIM_RTRNS | 10% | Percentage | C |
| CAR_DIM_RTRNS | 2.5% | Percentage | C |
| MESC_DIM_RTRNS | 1.25% | Percentage | C |
| TOM_ACT_PLANTED | 20 | Beds | I |
| CAR_ACT_PLANTED | 14 | Beds | I |
| MESC_ACT_PLANTED | 30 | Beds | I |

## Structure
Inputs: named inputs and derivations; Cost Structure: crop and farm P&L and labor; Marginal Cost: standalone schedules and graphs; Optimization: Solver decisions and constraints; Validation: acceptance and audit checks.

## Calculation logic
`c` is a crop prefix (TOM, CAR, MESC); `c_X` means the corresponding crop-specific name; c-prefixed expressions and expressions with (q) are specification notation, not literal Excel functions. Expand them into crop-specific worksheet formulas. `q` is a whole-bed quantity. Use the following named-range logic, not cell addresses.

```text
c_LHRS = c_ACT_PLANTED*c_HRS*SL*(1+c_DIM_RTRNS)^c_ACT_PLANTED
TF_REV = SUM(TOM_ACT_PLANTED*TOM_PRICE,CAR_ACT_PLANTED*CAR_PRICE,MESC_ACT_PLANTED*MESC_PRICE)
TOTAL_FERT_COST = SUM(TOM_ACT_PLANTED*TOM_FERT_PER_BED,CAR_ACT_PLANTED*CAR_FERT_PER_BED,MESC_ACT_PLANTED*MESC_FERT_PER_BED)
T_REQ_FLabor = SUM(TOM_LHRS,CAR_LHRS,MESC_LHRS)
F_HRS_USED = MIN(T_REQ_FLabor, FFHRS)
T_HRS_REQ = MAX(0,T_REQ_FLabor-F_HRS_USED)
T_WRK_REQ = ROUNDUP(T_HRS_REQ/TWRKHRS_Per_Season,0)
F_LABOR_COST = F_HRS_USED*FHRS_Rate
T_LABOR_COST = T_HRS_REQ*TWRKHRS_Rate
TOTAL_LABOR_COST = F_LABOR_COST+T_LABOR_COST
BLENDED_LABOR_RATE = IFERROR(TOTAL_LABOR_COST/T_REQ_FLabor,0)
c_LABOR_COST = c_LHRS*BLENDED_LABOR_RATE
T_VAR_COST = TOTAL_FERT_COST+TOTAL_LABOR_COST
T_CM = TF_REV-T_VAR_COST
T_EXP = T_VAR_COST+FC
NET_PROFIT = TF_REV-T_EXP
```
Standalone schedules for each c, q = 0 through c_BC (independent farmer-first allocation). Calculate MC and MP only for q >= 1:
```text
c_SA_LHRS(q) = q*c_HRS*SL*(1+c_DIM_RTRNS)^q
c_SA_LABOR_COST(q) = MIN(c_SA_LHRS(q),FFHRS)*FHRS_Rate
                   + MAX(0,c_SA_LHRS(q)-FFHRS)*TWRKHRS_Rate
c_FERT_COST(q) = q*c_FERT_PER_BED
c_TC(q) = c_SA_LABOR_COST(q)+c_FERT_COST(q)
c_MC(q) = c_TC(q)-c_TC(q-1)
c_MR(q) = c_PRICE
c_MP(q) = c_MR(q)-c_MC(q)
c_SP(q) = q*c_PRICE-c_TC(q)
c_SA_STATUS(q) = IF(OR(q>AB,c_SA_LHRS(q)>T_avail_FLabor),"INFEASIBLE","FEASIBLE")
```
Select maximum standalone profit among feasible quantities; graph MC and MR against beds (USD/bed) and identify P approximately equals MC separately by selecting the feasible q >= 1 that minimizes ABS(c_PRICE-c_MC(q)). Solver: GRG Nonlinear, maximize NET_PROFIT by changing c_ACT_PLANTED; nonnegative integers, each <= c_BC, sum <= AB, T_REQ_FLabor <= T_avail_FLabor, T_WRK_REQ <= MAXTWRK.

## Conventions
Charge consumed hours only, farmer first then temporary; exclude unused farmer salary. Allocate farm labor at the blended rate, but calculate standalone costs independently. Deduct FC only at farm level; crop profitability is revenue less fertilizer and allocated labor. Keep prices constant and full calculation precision; display dollars/hours to two decimals and beds/workers as integers. Show MC and MP at zero as N/A; retain all standalone schedule quantities but exclude those flagged INFEASIBLE by c_SA_STATUS(q) from selection. Display the first tomato bed quantity q >= 2 where TOM_MC(q) < TOM_MC(q-1); document the dip without explaining its cause (reserved for Stage 3).

## Validation rules
Published targets (Stage 2):

| Check | Target | Tolerance |
|---|---|---|
| Tomato beds | 10 | 0 beds |
| Carrot beds | 20 | 0 beds |
| Mesclun beds | 30 | 0 beds |
| Total beds | 60 | 0 beds |
| NET_PROFIT | 42762 | 1 USD |
| Tomato price approximately equals MC | 10 | 1 bed |
| Carrot price approximately equals MC | 10 | 1 bed |
| Mesclun price approximately equals MC | 6 | 1 bed |
| One tomato bed labor (1*2.5*36*1.10) | 99 | 0.01 hours |

Each numerical check: `IF(ABS(model-target)<=tolerance,"PASS","FAIL")`. Check all Solver constraints, formula integrity (no hardcoded calculated values; inputs propagate), no errors, circular references or unexpected blanks. Break numerical and constraint checks deliberately, then restore PASS. Run Solver from 0/0/0 and 20/0/0; record differences and check both against targets. Compare fifth-bed tomato MC with [Farm Profit Lab](https://adamwstauffer.github.io/ai-lms/farmlab.html) (within 1 USD).

## Outputs
Report optimal mix, planted/unused beds; crop and farm revenue, fertilizer, labor, contribution, fixed costs (farm only), total expenses and net profit; required/used farmer and temporary hours, workers, unused capacity and utilization (T_REQ_FLabor/T_avail_FLabor, formatted as a percentage), labor expenses and blended rate; standalone MC/MR/MP/profit schedules and graphs, selected P approximately equals MC quantities and first tomato MC dip bed number; validation results with model, target, tolerance, absolute difference, PASS/FAIL and overall PASS only when all checks pass.

## Audit findings
Solvers for 0/0/0 and for 20/0/0 both reached the same profit mix; therefore, no path dependencies were noted or seen. This was verified against the figures that were published in the case $42,762 profit and the 10/20/30 mix.
I was able to obtain Farm Profit lab's marginal cost indirectly by subtracting the price of the next tomato bed ($8,800) minus the additional 5th tomato bed's profit ($1,139). The lab provided $7661 and the workbook provided 7660.86, therefore they agree within the $1 tolerance.
The intentional validation break test was successful by breaking both the carrot and tomato bed counts on purpose.
