# Perfect Competition — Economic Analysis

## 1. Optimal Planting Decision
Crop with highest revenue per bed: Tomato (CostStructure!B5:D5)
Revenue per bed ($): $8,800 (CostStructure!B5)
Maximum permitted beds: 20 (Optimization!D16)
Optimal planted beds: 10 (Optimization!B5)
MC of the 10th bed ($): $8248.59 (MarginalCost!F15)
MC of the 11th bed ($): $9390.72 (MarginalCost!F16)
The model stops planting tomatoes at 10 beds because the benefit of planting more than that amount results in more marginal cost than profit gain.

## 2. Binding Constraints and Shadow Prices

**Constraints** 
Total available beds (Optimization!E15): 4, Slack
Tomato bed cap (Optimization!E16): 10, Slack
Carrot bed cap (Optimization!E17): 0, Binding
Mesclun bed cap (Optimization!E18): 0, Binding
Available labor hours (Optimization!E19): 1202.78, Slack
Maximum temporary workers (Optimization!E20): 0, Binding
Tomato non-negativity (Optimization!E21): 10, Slack
Carrot non-negativity (Optimization!E22): 20, Slack
Mesclun non-negativity (Optimization!E23): 30, Slack
Whole-number planting requirements (Optimization!F24:F26): OK, Feasibility
Because of the 4 slack beds, the constraint has unused capacity; 60 of 64 beds were used for optimization. Adding additional unrestricted planting land wouldn't increase profit at the current optimum.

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
Total labor hours at 4 beds (MarginalCost!B9): $527.08
Total labor hours at 5 beds (MarginalCost!B10): $724.73
Total labor hours at 6 beds (MarginalCost!B11): $956.64
Farmer's available field hours (Inputs!B15): $720.00
Farmer hourly labor rate (Inputs!B16): $34.72
Temporary worker hourly rate (Inputs!B18): $17.36
Tomato dip: Physical productivity doesn't change, it was the labor hours required are what changed. The labor hours costs increase at 5 and 6 beds.
Looking at the three MC charts and the correlated diminishing-return rates of 10% (Tomatoes), 2.5%(Carrots) and 1.25%(Mesclun), we can see why the marginal cost curves rise at different rates due to the diminishing return rate, while carrots and mesclun also experience the same labor-related dip as tomatoes.

The hourly cost of additional labor dips at bed 6 because the farmer has exhausted his hours and must use temporary workers at a lower hourly cost.

Tomato Marginal Cost Against Price
<img width="441" height="243" alt="image" src="https://github.com/user-attachments/assets/a4390538-303b-4701-9c39-4b35963351c3" />

Carrot Marginal Cost Against Price
<img width="441" height="243" alt="image" src="https://github.com/user-attachments/assets/343a6aac-47de-42a7-b4f7-72dd286a00b0" />

## 4. Standalone Crop Profitability
10 beds, P $8800, MC $828.59, TVC $61827.23, contribution $26172.77, AVC 618.27, ATC 8800, net $17372.77. Carrots: 20 beds, P $2094, MC $1688.95, TVC $38368.92, contribution $3511.08, AVC $1918.45, ATC $2358.45, net -$5288.92. Mesclun: 30 beds, P $2700, MC $2420.10, TVC $72922.19, contribution $8077.81, AVC $2430.74, ATC $2724.07, net -$722.19.

Only tomatoes can independently sustain the farm at 10 beds and generate profit of $26,172.77 before fixed costs and net profit of $6,172.77. The carrots and mesclun are profitable before fixed costs but can't cover the farm's $20000 fixed cost. The carrots and mesclun would be good to plant in order to cover the variables, using available resources, reduce risk and increase overall profits.

## 5. Hypothesis Evaluation
Hypothesis evaluation: My original hypothesis was partially supported. 30 mesclun was the correct assumption, but tomatoes and carrots were incorrect. Tomatoes were a -10 difference, and carrots were a +6 for optimized results. Considering the revenue made from tomatoes and carrots as compared to the margin profit, tomatoes was limited by the compounding labor requirements to plant more beds, while carrots was effect my the increased labor as the farmer reached his maxim hours. In a future decision in a similar scenario, I would take into account optimization of labor cost for efficiency and not just maximization of the product/s.
