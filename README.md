Changes Added to Ray Lab:

1. Added R square score calculation alongside MSE in both sequential and parallel training functions
   - train_and_score_model() returns 3 values: (n_estimators, mse, r2) instead of just 2


2. Created performance_metrics dictionary to track execution times and scores for both methods
   - Calculated and displayed: Sequential execution time, Parallel execution time, Speedup factor, Time saved

3. Implemented Ray-powered grid search over:

   - n_estimators: [50, 100, 150]
   - max_depth: [10, 20, None]
   - Parallelized all 9 configurations using @ray.remote



Displayed top 3 configurations sorted by MSE
