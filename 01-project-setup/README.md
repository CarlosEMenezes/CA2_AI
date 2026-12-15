# Warehouse Logistics: CSP and A*

Artificial Intelligence, L8_CA_2_AI, CCT College Dublin.
Carlos Eduardo Borges Torres de Menezes Neto (2023252)

## The problem

30 boxes of different sizes and weights must be placed in storage areas that limit the number of boxes, the volume and the weight.

- **Scenario 1:** five areas are open and every box must be stored.
- **Scenario 2:** area A3 is closed. Store the maximum number of boxes with the maximum weight.

## How to run

A separate environment keeps these libraries away from the ones Anaconda already has:

```
conda create -n warehouse-csp python=3.13 -y
conda activate warehouse-csp
pip install -r requirements.txt
python -m ipykernel install --user --name warehouse-csp
jupyter notebook CarlosMenezes_AI_DV_ICA.ipynb
```

In Jupyter choose **Kernel > Change Kernel > warehouse-csp**, then **Run All**. Each section runs its own tests, and the notebook stops if one fails.

### If ortools fails

`WinError 127` while importing `ortools` means Windows mixed its libraries with another version, usually Anaconda's. Only the CP-SAT cell in Section 5 is affected. Restart the kernel and run from the top, because `ortools` must load before `pandas`. If it still fails, use the separate environment above.
