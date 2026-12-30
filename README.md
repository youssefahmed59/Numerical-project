# When does a Schrödinger–Poisson solver converge?

[Read the analysis](./MATH306_Report_2.pdf) · [Get the Python code and results](./MATH306_Code_2.zip)

The potential in a gate-all-around silicon nanowire determines where electrons accumulate. That charge changes the potential. We wanted to understand why repeating those two calculations sometimes makes the error grow.

## A one-percentage-point difference

With charge held fixed during the Poisson update, keeping **84%** of the previous potential led to divergence. At **85%**, the same problem converged. The dominant eigenvalue of the linearized iteration predicted the boundary at about 84.3% for this device. The unstable error was concentrated in the contacts.

We also tried predicting how the charge would change during each update. The exponential predictor took 136–142 iterations. Refilling the computed quantum states took 7–18.

## Reproduce the figures

Extract the ZIP, open a terminal in `gaa_project` and run the following commands in a Python environment.

~~~sh
python -m pip install -r requirements.txt
python run_simulations.py
python make_figures.py
~~~

Start with `gaa_solver.py` for the physics. The simulation script writes CSV files to `results/`, and the plotting script reads them to rebuild the figures. Table XII in the report maps the equations to the corresponding functions.
