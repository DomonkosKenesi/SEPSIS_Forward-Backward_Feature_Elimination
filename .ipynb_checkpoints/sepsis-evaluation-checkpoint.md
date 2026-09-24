# Evaluation

We first define a score $U(s,t)$  for each prediction, i.e., for each patient $s$ and each time interval $t$ (each line in the data file):

$$
    U(s, t) =
    \begin{cases}
    U_\text{TP}(s, t), & \text{positive prediction at time } t \text{ for a septic patient } s, \\
    U_\text{FP}(s, t), & \text{positive prediction at time } t \text{ for a non-septic patient } s, \\
    U_\text{FN}(s, t), & \text{negative prediction at time } t \text{ for a septic patient } s, \\
    U_\text{TN}(s, t), & \text{negative prediction at time } t \text{ for a non-septic patient } s,
    \end{cases}
$$

The following figures illustrate the utility function for a sepsis patient (upper plot) with $t_\text{sepsis} = 48$ as an example, and a non-sepsis patient (lower plot).

![image](https://raw.githubusercontent.com/physionetchallenges/physionetchallenges.github.io/master/2019/utility_sepsis_diagram.svg)

![image](https://raw.githubusercontent.com/physionetchallenges/physionetchallenges.github.io/master/2019/utility_nonsepsis_diagram.svg)

This utility function rewards or penalizes classifiers using their predictions on each patient:

*   For patients that eventually have sepsis (i.e., with at least one `SepsisLabel` entry of 1), we reward classifiers that predict sepsis between 12 hours before and 3 hours after $t_\text{sepsis}$ , where the maximum reward is a parameter (1.0). We penalize classifiers that do not predict sepsis or predict sepsis more than 12 hours before $t_\text{sepsis}$ , where the maximum penalty for very early detection is a parameter (0.05) and the maximum penalty for late detection is also a parameter (-2.0).
*   For patients that do **not** eventually have sepsis (i.e., all `SepsisLabel` entries of 0), we penalize classifiers that predict sepsis, where the maximum penalty for false alarms is a parameter (0.05; equal to the very early detection penalty). We neither reward nor penalize those that do not predict sepsis.

We then compute a score for a classifier by summing $U(s,t)$ over each prediction, i.e., over each patient $s$ and each time interval $t$ (each line in the data file):

$$ U_\text{total}=\sum_{s \in S} \sum_{t \in T(s)} U(s,t) $$

To improve interpretability, we normalized the above classifier score so that the optimal classifier (highest possible score) receives a normalized score of 1 and that a completely inactive classifier (no positive predictions) receives a normalized score of 0:

$$ U_\text{normalized} = \frac{U_\text{total} - U_\text{no predictions}}{U_\text{optimal} - U_\text{no predictions}} $$

---

Source:
<https://github.com/physionetchallenges/physionetchallenges.github.io/blob/master/2019/index.md>
