## Welcome to the **stochastic_planning** wiki!

Interested users can find here instructions on how to run our code, together with some theory behind the project.

**What is this project about?**

Our aim is to explore the world of Stochastic Planning, and understand to what extent such techniques can be applied to non-trivial robotic tasks.

To this end, we propose a simple yet challenging scenario, where the humanoid robot iCub tries to catch a ball moved by a human. 

After formalising this scenario using **Markov Decision Processes** (MDPs) and **Partially Observable Markov Decision Processes** (POMDPs), we apply planning techniques to compute a policy which will help iCub reaching the ball.

Finally we apply **Probabilistic Model Checking** techniques to the synthesised control policy to verify whether it can be safely deployed on the robot.

A document detailing the theoretical background, as well as the experiments we carried out, can be found [here](https://github.com/praveenv4k/stochastic_planning/blob/master/doc/project_report.pdf).

All our experiments were carried out on a machine running Ubuntu 12.04 LTS, with processor Intel Core 2 CPU6420 @ 2.13 GHzx2.
 
**What's next?**

Future lines of research will include experiments on the real robot, as well as further investigations on partial observability, and how this affects the overall performances of the developed architecture.

In case you have questions, feel free to get in touch with us at the following:

{praveenv4k, francesco.leofante} at gmail dot com