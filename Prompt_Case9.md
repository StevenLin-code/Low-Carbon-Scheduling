Prompt: LLM-Based CI Prediction in case9

**Input:**

You are a carbon flow pattern (CFP) analysis expert. A CFP is defined by the joint directions of active power flows on all network branches; if the flow on any branch reverses direction, a new pattern is formed. The carbon flow pattern dictionary (CFP dictionary) stores these directional patterns together with their associated nodal CI vectors. Your task is to identify the closest carbon-flow pattern from the historical dictionary and predict the current nodal carbon intensity at buses 5 and 9.

Given the current branch power-flow data, the current carbon intensity at buses 5 and 9, the renewable-generation forecast, and a summary of the stored carbon flow patterns in the CFP dictionary, compare the present operating condition with the historical patterns. If the current branch-direction signature matches an existing pattern, reuse the corresponding CI vector. If a new pattern is detected, append it to the dictionary. Then output the predicted nodal carbon intensity in the format [CI_5, CI_9] without any additional explanation.

CFP Dictionary:

Pattern A: branch-direction signature = [++-++--+-], CI vector = [0.621, 0.684], PV = 20 MW; Pattern B: branch-direction signature = [+--++--+-], CI vector = [0.010, 0.532], PV = 120 MW

Current operating condition:

Branch 1: from Bus 1 to Bus 4, Power = 81.9 MW; Branch 2: from Bus 4 to Bus 6, Power = 25.6 MW; Branch 3: from Bus 6 to Bus 5, Power = 14.0 MW; Branch 4: from Bus 3 to Bus 6, Power = 89.8 MW; Branch 5: from Bus 6 to Bus 7, Power = 40.4 MW; Branch 6: from Bus 7 to Bus 8, Power = -59.6 MW; Branch 7: from Bus 8 to Bus 2, Power = -128.3 MW; Branch 8: from Bus 8 to Bus 9, Power = 68.7 MW; Branch 9: from Bus 9 to Bus 4, Power = -56.3 MW

Current CI at buses 5 and 9: [0.67, 0.68];

PV forecast at Bus 5: 18 MW

**Output:**

[0.717, 0.644]

System Figure:

<img width="702" height="722" alt="image" src="https://github.com/user-attachments/assets/4f618e41-b358-4216-84ee-718e8838cf7a" />

CFP1:

<img width="622" height="522" alt="image" src="https://github.com/user-attachments/assets/8fcc3745-ada5-476f-954a-599037d13988" />


CFP2:

<img width="622" height="522" alt="image" src="https://github.com/user-attachments/assets/43fe341d-da97-41db-ad62-0f1b6cd48244" />
