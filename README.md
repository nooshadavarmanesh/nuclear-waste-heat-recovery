# Thermal Modelling and Performance Analysis of Nuclear Waste Heat Recovery for District Heating

**Noosha Davarmanesh**  
Chemical Engineering Co-op Student | McMaster University  
Independent Engineering Project | December 2026

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![DWSIM](https://img.shields.io/badge/Simulation-DWSIM-blue)
![Engineering](https://img.shields.io/badge/Engineering-Thermodynamics-008080)

## Project Overview

Nuclear power plants reject significant amounts of low temperature thermal energy through their cooling systems. This project investigates the potential to recover this energy for district heating through direct heat exchange, heat pump assisted recovery, and combined recovery.

### Research Question

Under what operating conditions can nuclear waste heat be recovered for district heating, and when is heat pump assistance required?

## Key Findings

| Performance Parameter | Modelled Result |
|---|---:|
| District heating demand | 20 MW |
| District heating supply temperature | 55°C |
| District heating return temperature | 25°C |
| Baseline heat source temperature | 18°C |
| Estimated baseline heat pump COP | 5.10 |
| Baseline heat pump electrical power | 3.92 MW |
| Combined recovery power savings at 35°C | 18.95% |

These results represent hypothetical operating scenarios rather than measured nuclear power plant performance.

## Recovery Strategies

| Alternative | Configuration |
|---|---|
| A | Direct heat recovery using a heat exchanger |
| B | Heat pump-assisted recovery |
| C | Combined heat exchanger and heat pump recovery |

## Methodology

- Developed thermodynamic energy balances and heat transfer calculations.
- Modelled three recovery configurations using DWSIM.
- Applied the effectiveness-NTU method to evaluate heat exchanger performance.
- Developed a Python model to estimate heat pump COP, thermal recovery and electrical power requirements.
- Conducted sensitivity analysis to investigate the effect of source temperature on system performance.
- Compared analytical calculations with process simulation results.

## Results and Analysis

### Direct Heat Recovery

![Direct Heat Recovery](01_Direct_Heat_Recovery.png)

Direct heat recovery is limited by the temperature difference between the cooling water and district heating return water. Under the selected baseline conditions, direct recovery cannot provide useful heating.

### Heat Pump Performance

![Heat Pump COP](02_Heat_Pump_COP.png)

Increasing the heat source temperature reduces the required temperature lift and increases the estimated heat pump COP.

![Electrical Power](03_Heat_Pump_Electrical_Power.png)

Higher source temperatures reduce the electrical power required to meet the specified heating demand.

### Combined Recovery Strategy

![Recovery Strategy Comparison](04_Recovery_Strategy_Comparison.png)

When the heat source temperature exceeds the district heating return temperature, direct heat exchange can preheat the return water and reduce the remaining heat pump load.

![Electrical Power Savings](05_Electrical_Power_Savings.png)

At a hypothetical source temperature of 35°C, combined recovery reduces modelled heat pump electrical power consumption by approximately 18.95% compared with heat pump-only recovery.

## Project Files

### Technical Documentation

- [Technical Report](Project_01_Technical_Report.pdf)
- [Technical Calculations](Nuclear_Waste_Heat_Technical_Calculation.pdf)
- [Research Log](Project_01_Research_Log.pdf)

### Python Performance Model

- [Jupyter Notebook](Nuclear%20Waste%20Heat%20Recovery%20Model.ipynb)

### DWSIM Process Simulations

- [Alternative A: Direct Heat Recovery](Alternative_A_Heat_Exchanger.dwxmz)
- [Alternative B: Heat Pump Recovery](Alternative_B_Heat_Pump.dwxmz)
- [Alternative C: Combined Recovery](Alternative_C_Combined_Recovery.dwxmz)

## Software and Technical Skills

- Python, NumPy, Pandas and Matplotlib
- Jupyter Notebook
- DWSIM process simulation
- Thermodynamics and energy balances
- Heat exchanger modelling
- Heat pump performance analysis
- Parametric sensitivity analysis
- Technical research and engineering documentation

## Running the Python Model

The notebook requires Python and the following libraries:

```bash
pip install numpy pandas matplotlib jupyter
```

Open the notebook in Jupyter and run the cells sequentially.

## Limitations

This project uses simplified steady-state models and literature-informed assumptions. The heat pump model does not simulate a complete refrigerant cycle. Actual cooling water availability, environmental discharge constraints, auxiliary equipment requirements and economic feasibility have not been evaluated.

Agreement between analytical calculations and DWSIM results demonstrates computational consistency rather than experimental validation.

## Conclusion

Heat pump-assisted recovery provides a potential pathway for utilizing low-temperature nuclear waste heat under the selected baseline conditions. Combined recovery can reduce electrical power requirements when the source temperature is sufficiently high to support direct heat exchange.

The results demonstrate the importance of heat source temperature when evaluating thermal energy recovery strategies.

## References

1. [Hedayati Nasab et al. (2026)](https://doi.org/10.1080/19942060.2026.2711546)
2. [Hu et al. (2017)](https://www.sciencedirect.com/science/article/abs/pii/S1359431116323122)
3. [Østergaard et al. (2022)](https://doi.org/10.1016/j.energy.2022.123529)
4. [Pieper et al. (2019)](https://doi.org/10.5278/ijsepm.2019.20.6)
5. [Safa (2012)](https://doi.org/10.1016/j.ijepes.2012.04.052)

Full reference details are provided in the technical report and research log.


---

**Author:** Noosha Davarmanesh  
McMaster University | Chemical Engineering Co-op
