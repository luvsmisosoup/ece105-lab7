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

### Its answer (word for word)

### Right, partly right, or wrong? How do you know?

(Did it say why the number was exactly 0, or only that you cannot divide by 0? With its fix, does the
run still stop early?)

## Issue 5: Rastrigin's answer is wrong

### My prompt

### Its answer (word for word)

### Right, partly right, or wrong? How do you know?

(Did it agree that the swarm was stuck in a local minimum? What did your experiment show?)
