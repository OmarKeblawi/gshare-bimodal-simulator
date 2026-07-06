# Branch Prediction Simulator Walkthrough

## Project Overview

### Directory Structure & Files
*   **`src/predictor.py`**: This is the core of the assignment. It contains the hardware logic for the branch predictor. This is the only file you had to modify to implement the 2-bit counters, history registers, and table indexing.
*   **`src/lab_utils.py`**: This is the "infrastructure" file provided by the course staff. It handles all the heavy lifting: reading the trace files, feeding the branch data to your predictor one by one, keeping track of your predictor's accuracy, and generating the Matplotlib graphs. You don't need to modify this file.
*   **`traces/` (Folder)**: Contains `.trace` files. These are the input datasets. Each file represents a sequence of assembly branch instructions recorded from a real or synthetic program.
*   **`tests/` (Folder)**: Contains Pytest unit tests to automatically check if the logic you wrote in `predictor.py` is correct.
*   **`branch_prediction.ipynb`**: The interactive Jupyter Notebook. This is the main "driver" that ties everything together. It imports your predictor, imports the traces, runs the experiments, and displays the graphs.

### Code Flow & How They Connect
1.  **Start:** You run cells in `branch_prediction.ipynb`.
2.  **Load Data:** The notebook uses `lab_utils.py` to open a `.trace` file from the `traces/` folder and read the sequence of branches.
3.  **Initialize Predictor:** The notebook creates an instance of your `BranchPredictor` (from `predictor.py`) configured with specific settings (like `global-global` or `gshare`).
4.  **Simulate:** `lab_utils.py` loops through the trace data, feeding each branch address and outcome into your `predictor.predict_and_update()` function.
5.  **Record:** `lab_utils.py` records every prediction your code makes and compares it against the actual outcome to calculate accuracy.
6.  **Output:** Finally, `lab_utils.py` takes the recorded data and plots it using Matplotlib. The output (graphs, tables) is displayed directly inside the Jupyter Notebook. When we ran `jupyter nbconvert` earlier, this entire notebook with its outputs was saved as `branch_prediction.html`.

---

## Notebook Walkthrough: Section by Section

### Part 1: 2-bit Saturating Counter
**Overview:** This section isolates and tests just the 2-bit counter logic (`counter_predict` and `counter_update`) without any history tables. It proves that the counter can "saturate" at 0 and 3 and requires two mispredictions to change its bias.

**Code Breakdown:**
*   `outcomes_text = "T T T N T T T N T N N N T T T T N"`: Defines a hardcoded sequence of branch outcomes to test.
*   `outcomes = [c == "T" for c in outcomes_text.split()]`: Converts the text into a list of Python booleans (`True` for T, `False` for N).
*   `result = simulate_single_counter(outcomes, predictor)`: Calls a utility function that feeds this sequence into your `counter_update` function one by one and tracks the counter's state at each step.
*   `plot_counter_evolution(result, ax=ax)`: Takes the tracked states and plots them on the timeline, generating the zigzag graph that bounces between SNT, WNT, WT, and ST.

### Part 2: Simple Global Predictor
**Overview:** This introduces the Global History Register (GHR). It tests how the predictor behaves when all branches share a single history register and a single Pattern History Table (PHT).

**Code Breakdown:**
*   `loop_cfg = predictor.PredictorConfig(...)`: This defines the hardware configuration. It sets `history_size=4`, `history_mode="global"`, and `table_mode="global"`. Notice `share=False`, meaning no XORing (no gshare yet).
*   `evaluate_predictor(loop_cfg, str(TRACES_DIR / "loop_pattern.trace"), predictor)`: This is the main simulation command. It takes the configuration we just made, loads the `loop_pattern.trace` file, and runs it through the simulator.
*   `plot_prediction_timeline(...)`: Takes the output from the simulation and generates the timeline graph. You see the grey line (actual) and the green/red dots (predictions) showing the warm-up phase followed by perfect prediction.

### Part 3: Local History
**Overview:** This section changes the configuration to use local history (`local-global`). It demonstrates how assigning a private history register to each branch allows the predictor to easily learn interleaved, per-branch patterns.

**Code Breakdown:**
*   **The Demo Loop:** 
    ```python
    for _ in range(8):
        bp.predict_and_update(0x100, True)
    ```
    This short snippet manually trains branch `0x100` to be strongly taken. It then immediately tests `0x140`. Because `0x100` and `0x140` have the same index but different tags, it triggers a **tag miss**, proving your `get_local_index` and `get_local_tag` functions work.
*   `alt_cfg = predictor.PredictorConfig(...)`: Creates a new configuration with `history_mode="local"`.
*   `evaluate_predictor(alt_cfg, ... "alternating.trace", ...)`: Runs the simulation on the `alternating.trace`.
*   `plot_prediction_timeline(...)`: Plots the results, showing how quickly the local predictor adapts to the alternating pattern.

### Part 4: Local Tables vs a Global Table
**Overview:** This section compares the storage costs of different configurations. It highlights the massive memory overhead of using a completely private PHT for every branch (`local-local`).

**Code Breakdown:**
*   `configs = predictor_configs(predictor, ...)`: This utility generates all 5 standard configurations at once (`global-global`, `gshare`, `local-global`, `lshare`, `local-local`).
*   `bp.storage_bits()`: A loop iterates through each configuration and calls this built-in function to calculate exactly how many bits of hardware memory the design requires. It prints this to the screen.
*   `compare_predictors(...)`: Runs a batch simulation, testing all 5 configurations against a subset of traces (`alternating`, `correlated_branches`, `mixed_workload`) to generate a comparison table.

### Part 5: lshare and gshare
**Overview:** This section tackles the problem of **aliasing**—when two different branches accidentally map to the same PHT counter. It demonstrates how XORing the branch address with the history (`gshare`) spreads the accesses out and solves the collision.

**Code Breakdown:**
*   `aliasing_cfg_pairs = {...}`: Creates pairs of configurations to test: plain `global-global` vs `gshare`, and plain `local-global` vs `lshare`.
*   `compare_predictors(...)`: Runs these pairs against `aliasing_bad.trace` and `aliasing_good.trace`.
*   `plot_pht_accesses(...)`: This generates the bar charts. It looks at the `pht_index_history` list (which recorded every PHT index the predictor accessed) and counts them up. The resulting plots visually prove that `gshare` flattens the distribution on the `aliasing_good` trace, stopping the counters from fighting.

### Part 6: Experiments and Predictor Comparison
**Overview:** The grand finale. This runs every configuration against every trace to produce the ultimate performance vs. cost tradeoff analysis.

**Code Breakdown:**
*   `summary = compare_predictors(configs, all_traces, predictor)`: The ultimate batch run. It tests all 5 configurations against all 8 traces. This takes a few seconds to run and produces the massive accuracy table.
*   `plot_accuracy_vs_storage(...)`: Generates the scatter plot. It averages the accuracy of each configuration across all traces (Y-axis) and plots it against its storage cost in bits (X-axis).
*   `ax.bar(...)`: Generates the side-by-side bar chart showing total mispredictions per trace, making it easy to see which predictor "won" on which trace.
*   `plot_prediction_timeline(...)`: Generates one final timeline graph showing `gshare` operating on a realistic `mixed_workload` trace.
