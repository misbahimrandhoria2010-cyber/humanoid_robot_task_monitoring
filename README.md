# humanoid_robot_task_monitoring
 **Author:** Misbah Imran (`misbahimrandhoria2010-cyber`)  ### Overview This notebook builds and evaluates a machine learning pipeline to classify five physical tasks performed by a healthy humanoid robot (`Walking_Flat`, `Object_Pick_Place`, `Stair_Climbing`, `Balance_Hold`, and `Fast_Turn`) over a telemetry window.
### Why 100% Accuracy Here Isn't Overfitting
Getting 100% accuracy usually sounds suspicious, but here it comes down to **clean, well-separated sensor data**—each robot task has a very distinct physical signature. To make sure the model wasn't just memorizing rows, I proved it in three ways:

* **No Data Leakage:** Used a strict chronological split (`shuffle=False`), training on past steps and testing on unseen future steps.
* **Consistent Cross-Validation:** Scored **1.00 across all 5 folds** using `TimeSeriesSplit`.
* **Live Sanity Checks:** Tested brand-new custom sensor inputs (stationary balance vs. fast walking), and it predicted every state accurately.

### Why This Matters in the Market
As **humanoid robotics** moves into warehouses, factories, and healthcare, robots need instant self-awareness. Real-time task monitoring helps companies **save battery life**, **prevent motor wear and tear**, and **keep autonomous operations safe** without heavy compute costs.
