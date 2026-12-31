# Advanced Demand Forecasting (Excel + Solver)

An analytical project comparing the effectiveness of two sales forecasting strategies: **Top-Down** vs. **Bottom-Up**. The goal was to determine the most cost-effective and maintainable forecasting approach for the "Superstore" retail chain.

## Business Problem
The company required a reliable sales forecast to support inventory planning. Research Question: Is it worth investing time in building separate models for each category (**Bottom-Up**), or is a single aggregated model sufficient (**Top-Down**)?

## Methodology and Tools
- **Engine:** Excel (Holt-Winters Triple Exponential Smoothing).
- **ETL:** Power Query (cleaning and aggregation of raw transactional data).
- **Optimization:** Excel Solver (GRG Nonlinear) – automated tuning of Alpha, Beta, and Gamma parameters to minimize training error.
- **Validation Discipline:** Fixed-origin out-of-sample checks (no test-set leakage during optimization) and explicit horizon-step formulas across the forecast sheets.
- **Success Metric:** MAPE (Mean Absolute Percentage Error).

## Key Business Insights
1. **Cost Efficiency:** Rather than converging on an identical ~43% error as an earlier leaked draft suggested, strict validation showed that the simpler **Top-Down** approach outperformed the category-level **Bottom-Up** hierarchy, which was more prone to over-forecasting and error amplification.
2. **Recommendation:** Adopting the **Top-Down** method is recommended. It delivers stronger stability with roughly 3x less analyst workload and lower operational risk.
3. **IT Implications:** Lower model complexity results in easier maintenance, cleaner formula auditing, and faster report calculation times.

## File Structure
- `Conclusion & Comparison` – Executive dashboard comparing the methods.
- `Forecast_TopDown` – Main aggregated model (optimized via Solver).
- `Forecast_Technology`, `Forecast_Furniture`, `Forecast_Office_Supplies` – Category-level models with parameter controls and error diagnostics.
- `Aggregated_Data` – Data after the ETL process in Power Query.
- `README` – Project overview, methodology notes, and business recommendation.
