# Perfect Competition — Economic Analysis

## 1. Optimal Planting Decision
Crop with highest revenue per bed: Tomato (CostStructure!B5:D5)
Revenue per bed ($): $8,800 (CostStructure!B5)
Maximum permitted beds: 20 (Optimization!D16)
Optimal planted beds: 10 (Optimization!B5)
MC of the 10th bed ($): $8248.59 (MarginalCost!F15)
MC of the 11th bed ($): $9390.72 (MarginalCost!F16)
Planting Mix: 10/20/30 (Optimization!B5:B7)
Net Profit ($): $42,761.66 (Optimization!B12)
The model stops planting tomatoes at 10 beds because the benefit of planting more than that amount results in marginal cost exceeding marginal revenue. The optimal planting mix would be 10 tomato beds, 20 carrot beds,  and 30 mesclun beds, using 60 of the 64 available beds. This mix would provide a seasonal net profit of $42,761.66

## 2. Binding Constraints and Shadow Prices

### Constraints

| Constraint | Cell Reference | Slack / Value | Status |
|---|---|---:|---|
| Total available beds | Optimization!E15 | 4 | Slack |
| Tomato bed cap | Optimization!E16 | 10 | Slack |
| Carrot bed cap | Optimization!E17 | 0 | Binding |
| Mesclun bed cap | Optimization!E18 | 0 | Binding |
| Available labor hours | Optimization!E19 | 1,202.78 | Slack |
| Maximum temporary workers | Optimization!E20 | 0 | Binding |
| Tomato non-negativity | Optimization!E21 | 10 | Slack |
| Carrot non-negativity | Optimization!E22 | 20 | Slack |
| Mesclun non-negativity | Optimization!E23 | 30 | Slack |
| Whole-number planting requirements | Optimization!F24:F26 | OK | Feasibility |
| Carrot price | MarginalCost!T25 | $2,094 | Above MC |
| Carrot marginal cost | MarginalCost!S25 | $1,688.95 | Below Price |
| Mesclun price | MarginalCost!AF35 | $2,700 | Above MC |
| Mesclun marginal cost | MarginalCost!AE35 | $2,420.10 | Below Price |

Because of the 4 slack beds, the constraint has unused capacity; 60 of 64 beds were used for optimization. Adding additional unrestricted planting land wouldn't increase profit at the current optimum. The baseline net profit is $42,761.66. Reoptimizing the model after relaxed constraints shows that an additional carrot bed increases profit by $352.50, a mesclun bed by $246.48, and an additional temporary worker by $0. Due to the carrot cap, I'd only pay a max of $352.49.

The temporary worker constraint is binding because the maximum number of workers is already being used, but adding another worker provides no additional profit because the carrot and mesclun bed caps still limit production. 1,202.78  labor hours were unused.

**Crop caps** 
Carrot price (T25): $2094
Carrot MC (S25): $1688.95
Mesclun price (AF35): $2700
Mesclun MC (AE35): $2420.10
Economics isn't what's stopping further production of carrots and mesclun as they're still generating positive marginal profit at the crops cap, its the bed cap that the limiting factor.

**Shadow-price testing** 
Additional carrot bed: New profit $43,114.16, Mix 10/21/30, Profit increase $352.50
Additional mesclun bed: New profit $43,008.14, Mix 10/20/31, Profit increase $246.48
Additional temporary worker: New profit $42761.66, Mix 10/20/30, Profit increase $0
I would relax the carrot bed constraint first, and the maximum I would pay is $352.49.

## 3. Marginal Cost Curves
Tomato MC before the dip (MarginalCost!F10): $7660.86
Tomato MC at the dip (MarginalCost!F11): $4906.28
Bed number where MC falls (MarginalCost!A11): 6
Total labor hours at 4 beds (MarginalCost!B9): 527.08
Total labor hours at 5 beds (MarginalCost!B10): 724.73
Total labor hours at 6 beds (MarginalCost!B11): 956.64
Farmer's available field hours (Inputs!B15): 720.00
Farmer hourly labor rate (Inputs!B16): $34.72
Temporary worker hourly rate (Inputs!B18): $17.36

Looking at the three MC charts and the correlated diminishing-return rates of 10% (Tomatoes), 2.5%(Carrots) and 1.25%(Mesclun), we can see why the marginal cost curves rise at different rates due to the diminishing return rate, while carrots and mesclun also experience the same labor-related dip as tomatoes. Tomatoes see the highest rate of diminishing returns relative to growth of marginal cost.

The hourly cost of additional labor dips at bed 6 because the farmer has exhausted his hours and must use temporary workers at a lower hourly cost. The hourly cost of additional labor dips at bed 6 for tomatoes, since the other crops transition at different quantities.

Tomato Marginal Cost Against Price
<img width="441" height="243" alt="image" src="https://github.com/user-attachments/assets/a4390538-303b-4701-9c39-4b35963351c3" />

Carrot Marginal Cost Against Price
<img width="441" height="243" alt="image" src="https://github.com/user-attachments/assets/343a6aac-47de-42a7-b4f7-72dd286a00b0" />

## 4. Standalone Crop Profitability
### Profitability Analysis

| Metric | Tomatoes | Carrots | Mesclun |
|---|---:|---:|---:|
| Beds planted | 10 | 20 | 30 |
| Price per bed | $8,800.00 | $2,094.00 | $2,700.00 |
| Marginal cost (MC) | $8,248.59 | $1,688.95 | $2,420.10 |
| Total revenue | $88,000.00 | $41,880.00 | $81,000.00 |
| Total variable cost (TVC) | $61,827.23 | $38,368.92 | $72,922.19 |
| Profit before fixed costs | $26,172.77 | $3,511.08 | $8,077.81 |
| Fixed costs | $20,000.00 | $20,000.00 | $20,000.00 |
| Average variable cost (AVC) | $6,182.72 | $1,918.45 | $2,430.74 |
| Average total cost (ATC) | $8,182.72 | $2,918.45 | $3,097.41 |
| Net profit | **$6,172.77** | **-$16,488.92** | **-$11,922.19** |

### Workbook References

All references below are from the MarginalCost worksheet unless otherwise noted.

| Metric | Tomatoes | Carrots | Mesclun |
|---|---|---|---|
| Total variable cost | MarginalCost!E15 | MarginalCost!R25 | MarginalCost!AD35 |
| Marginal cost | MarginalCost!F15 | MarginalCost!S25 | MarginalCost!AE35 |
| Marginal revenue | MarginalCost!G15 | MarginalCost!T25 | MarginalCost!AF35 |
| Standalone net profit | MarginalCost!I15 | MarginalCost!V25 | MarginalCost!AH35 |
| Fixed costs | Inputs!B7 | Inputs!B7 | Inputs!B7 |

### Standalone Profitability Assessment

Only tomatoes can independently sustain the farm at 10 beds, generating $26,172.77 before fixed costs and a net profit of $6,172.77. At $8,800 per bed, the price exceeds marginal cost (MC) of $8,248.59, average variable cost (AVC) of $6,182.72, and average total cost (ATC) of $8,182.72, allowing tomatoes to cover all costs and generate profit.

Carrots and mesclun also have prices above their MC and AVC, meaning they generate positive marginal profit and cover their variable costs. However, their prices of $2,094 and $2,700 are below their ATC of $2,918.45 and $3,097.41, so neither can independently cover the farm's $20,000 fixed cost. Both crops would still be worth planting to utilize available resources and increase overall profits.

## 5. Hypothesis Evaluation
My original hypothesis was partially supported. The prediction of 30 mesclun beds was correct, but tomatoes and carrots were incorrect. Tomatoes had a -10 difference, going from 20 predicted beds to 10 optimized beds, while carrots had a +6 difference, increasing from 14 to 20 beds. Considering the revenue made from tomatoes and carrots compared to marginal profit, tomatoes were limited by the compounding labor requirements and diminishing returns of 10%; additional tomato beds beyond 10 generate negative marginal profit. 

Carrots, however, were not limited by labor availability but reached their maximum production cap of 20 beds, with 1,202.78 labor hours still available. The optimized results used 60 of the 64 available beds. 

In a future decision in a similar scenario, I would take into account optimizing labor costs for efficiency and not just maximizing the production of the crops.
