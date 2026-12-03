Stride-Ordered Dining (SOD) - code accompanying the paper
python3 experiments.py            # E1-E9 -> results.json (~2 min)
python3 plots.py && python3 plots2.py   # figures -> figs/
python3 run_demo.py               # protocol summary + SOD trace
python3 sod_threads.py --mode sod --tickets 1 2 4 2 1 --seconds 8   # real threads
Modes for sod_threads.py: naive | hier | atomic | sod
