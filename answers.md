# Lab 7: answers

Your name: Kelly Shea

For each issue, fill in Reproduce to Confirm **before** you change any code. Then fix it and test it.

## Issue 3: report.py crashes

- Reproduce (the command, and the last line it printed):
python report.py — AttributeError: 'Particle' object has no attribute 'gbest'. Did you mean: 'pbest'?
- Where (the lowest frame: file, line, and the code on that line):
pso_v3.py, line 46, in get_pbest: return self.gbest
- Hypothesis (one sentence):
get_pbest() is returning the wrong attribute because a Particle stores its personal-best position in self.pbest, not self.gbest.
- Confirm (an experiment of 1 to 3 lines, and what it printed): I created a Particle and ran print(p.__dict__). It printed the Particle's attributes, including 'pbest': array([-4.64596728, -3.87295656]), but there was no gbest attribute.
- Fix (the line before, and after; which file?):
In pso_v3.py, changed return self.gbest to return self.pbest.
- Test (its name; it failed before the fix, and passes after):
test_get_pbest. Before the fix, pytest reported 1 failed, 5 passed. After the fix, pytest reported 6 passed.

## Issue 4: the sphere crashes on [0, 10]

- Reproduce (the command, and the last line it printed):
python pso_v3.py sphere 2 20 0 10 100 — ZeroDivisionError: division by zero
- Where (the lowest frame: file, line, and the code on that line):
pso_v3.py, line 126, in pso_solve: if (old - history[-1]) / old < tol:
- Hypothesis (one sentence): why is the number you divide by exactly 0?
A particle can move below the lower bound and np.clip can place it exactly at [0, 0]; for the sphere function, [0, 0] has a fitness of exactly 0.0, so the old best value can eventually be exactly zero.
- Confirm (an experiment of 1 to 3 lines, and what it printed): I ran pso_solve("sphere", swarm, 100, patience=1000) to disable the normal early stop. The last 25 values in history were all 0.0, and print(swarm[gidx].get_pbest()) printed [0. 0.].
- What should the early stop do when the best value is exactly 0, and stays 0?
It should stop early because the best value is no longer improving and the sphere function has already reached its exact minimum.
- Fix (the line before, and after):
Changed if (old - history[-1]) / old < tol: to if old == 0 or (old - history[-1]) / old < tol:
- Test (its name; it failed before the fix, and passes after):
test_zero_best_stops_early. Before the fix, pytest reported 1 failed, 6 passed with a ZeroDivisionError. After the fix, pytest reported 7 passed.

## Issue 5: Rastrigin's answer is wrong

- Reproduce (the command, and what it printed):
python pso_v3.py rastrigin 2 20 -5.12 5.12 100 — rastrigin: best x = [0. 1.6587], f(x) = 10, iterations run: 45
- Expected (what, and why):
The minimum should be 0 at the origin [0, 0], as stated in the Rastrigin function's docstring.
- Hypothesis (one sentence): is the swarm stuck, or is something else wrong?
The swarm was not necessarily stuck; the implementation of rastrigin() itself could be calculating the objective incorrectly by ignoring one of the dimensions.
- Confirm (an experiment of 1 to 3 lines, and what it printed): I called rastrigin() directly. rastrigin(np.array([0.0, 0.0])) printed 10.0, and the values at [1.0, 0.0] and [-1.0, 0.0] were both 11.0. Since the function returned the wrong value at the known minimum without using PSO, the problem was in rastrigin(), not a stuck swarm.
- Fix (the line before, and after):
Changed range(n - 1) to range(n) in the return line of rastrigin() so that every dimension is included.
- Test (its name; it failed before the fix, and passes after):
test_rastrigin_known_values_and_symmetry. Before the fix, pytest reported 1 failed, 7 passed because the origin returned 10.0 instead of 0.0. After the fix, pytest reported 8 passed.

## Three questions

1. Issue 3's bug was in `pso_v3.py` from the start, yet every run and all five of Wednesday's tests
   passed. Why?
   The previous runs and tests never called get_pbest(), so the incorrect self.gbest line was never executed. report.py exposed the bug because it called get_pbest().
2. Issue 4: how can the best value be exactly 0.0? Why does the same run on [-10, 10] never crash?
On [0, 10], a particle that moves below the lower bound can be clipped exactly to 0. A particle can therefore reach [0, 0], where the sphere function has an exact value of 0.0. On [-10, 10], zero is not a clipping boundary, so clipping an out-of-bounds particle does not place it directly at the origin.
3. Issue 5: the user guessed a local minimum. What showed that the swarm was not stuck?
Calling rastrigin() directly at [0, 0] returned 10.0 even though the known value there is 0. This test did not use the swarm at all, so it showed that the incorrect result came from the Rastrigin function itself rather than the swarm being stuck in a local minimum.
