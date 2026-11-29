# AI log: Lab 7

Your name: Kelly Shea

Tool: ChatGPT Edu (if you used another, say which)

For each issue: what you asked, what it said, and whether it was right. Paste both exactly; you may
cut parts of the answer that have nothing to do with the bug.

## Issue 3: report.py crashes

### My prompt
I ran python report.py. It crashes when report.py calls p.get_pbest(). The lowest traceback frame is pso_v3.py, line 46, in get_pbest, where it executes return self.gbest. Python says Particle has no attribute gbest and suggests pbest. What could make this value wrong here? Give me one or two hypotheses I can test. Don't change any code yet.

### Its answer (word for word)
The most likely hypothesis is that get_pbest() is returning the wrong attribute. A Particle appears to store its personal-best position as self.pbest, while self.gbest either doesn't exist or belongs conceptually to the swarm/global-best logic. A second possibility is that self.gbest was intended to be initialized elsewhere but never is. Check the Particle initialization to see which attributes actually exist before changing the method.

### Right, partly right, or wrong? How do you know?
Right. I created a Particle and printed p.__dict__. It showed that the Particle has a pbest attribute but no gbest attribute. I then changed get_pbest() in pso_v3.py from return self.gbest to return self.pbest. I did not change report.py. My new test_get_pbest failed before the fix and all 6 tests passed after the fix. Running python report.py also worked without the AttributeError.

(Did it fix pso_v3.py, or change report.py so the error goes away?)

## Issue 4: the sphere crashes on [0, 10]

### My prompt
I run python pso_v3.py sphere 2 20 0 10 100. I get a ZeroDivisionError in pso_solve at if (old - history[-1]) / old < tol:. old is the best fitness from 20 iterations earlier. The same sphere run on [-10, 10] does not crash. Why could old become exactly 0.0 when the bounds are [0, 10]? Give me one or two hypotheses I can test. Don't change any code yet.

### Its answer (word for word)
One likely hypothesis is that a particle moves below the lower bound of 0, and the code uses np.clip to constrain its position. Clipping a negative coordinate to the lower bound can place a particle exactly at 0. For the sphere function, the origin has fitness exactly 0.0, so if the particle reaches [0, 0] through clipping, the global best can become exactly zero. After that value remains in the history for 20 iterations, old can be 0.0, causing the relative-change calculation to divide by zero. On [-10, 10], clipping a particle to a boundary gives -10 or 10, rather than the sphere's optimum at 0, so clipping does not place the particle exactly at the optimum.

### Right, partly right, or wrong? How do you know?

(Did it say why the number was exactly 0, or only that you cannot divide by 0? With its fix, does the
run still stop early?)

Right. I disabled the normal early stop by using patience=1000. The last 25 values in history were all exactly 0.0, and the best particle's pbest was [0. 0.]. This showed that the optimizer could reach the exact sphere minimum because 0 is the clipping boundary. After the fix, the original command stopped after 23 iterations with f(x) = 0 instead of crashing.

## Issue 5: Rastrigin's answer is wrong

### My prompt

### Its answer (word for word)

### Right, partly right, or wrong? How do you know?

(Did it agree that the swarm was stuck in a local minimum? What did your experiment show?)
