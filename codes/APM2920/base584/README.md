# Base code and affine-extension comparison

[HX.txt](HX.txt) and [HZ.txt](HZ.txt) use the first component of the [length-2,920 construction](../construction.json) with lift size 73. Their zero-based qubit index is 8 u + c. Exclusion through weight 14 in both sectors, even parity, and the [weight-16 X witness](witness_X_16.json) give minimum distance 16. The [weight-24 X witness](witness_X_24.json) was the first hit for the weight-24 decision run.

The measurements use an Apple M4 Pro. Keys identify the lift size (73 or 365), logical sector where applicable, and cutoff. The [all-seed search](all_seeds.json) used six threads, excluded seed generation and continued after hits. The sha fields identify the original sector search inputs. To reconstruct an input, write the five numbers P, 73, 8, 3 and the multiplier (27 or 246) as the first line. Append the opposite check rows and then the same-sector rows. Use single spaces and a final newline.

The [decision search](decision.json) used one thread and stopped at the first witness, starting with X. [Timing records](timings.json) include seed generation. The table uses the median of five base-code decision runs and individual measurements otherwise. Times in seconds depend on concurrent system load. The hit counts in the all-seed search can include repeats.
