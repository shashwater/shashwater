# Shashwat Dwivedi

Georgia Tech Computer Engineering '27. I like AI infrastructure, networking and agents, and I build things to see how they actually behave.

Right now: ML Lead at 6th Player (basketball film analysis), undergrad research at Georgia Tech's Uncommon Sense Labs, and looking for new-grad roles starting May 2027. Interned at Cisco twice.

## Things I've built

**[parallel-lab](https://github.com/shashwater/parallel-lab)** - How GPT-scale models get trained across many GPUs, rebuilt small. Real all-reduce over TCP sockets, plus a planner that estimates training speed and checks itself against NVIDIA's published Megatron-LM numbers. The sockets run on one small machine and the planner is a model, not a GPU run.
`Python` `NumPy` `sockets`

**[agentcheck](https://github.com/shashwater/agentcheck)** - A test harness for AI agents. It throws tricky and adversarial requests at an agent and flags when a change makes it worse. Tried on small local Qwen models; they struggled, which was the point.
`Python` `llama.cpp` `GitHub Actions`

**[temple-run-gesture-controller](https://github.com/shashwater/temple-run-gesture-controller)** - Play Temple Run with hand gestures through a webcam. **[gesture-bench](https://github.com/shashwater/gesture-bench)** measures how well it reads gestures, and the fix for tilted hands that came out of it.
`Python` `OpenCV` `MediaPipe`

**[flowbench](https://github.com/shashwater/flowbench)** and **[llm-latency-probe](https://github.com/shashwater/llm-latency-probe)** - Small benchmarking tools: voice dictation speed and accuracy, and LLM response speed under load.
`Python` `Whisper`

## Elsewhere

- **Cisco:** multi-agent systems for AI datacenter networking, and test automation on Nexus switches.
- **6th Player:** player tracking and jersey-number detection for basketball video.
- **Uncommon Sense Labs:** working on SenseCompiler, an agent that helps pick health-sensing datasets from plain-English goals (research code, not public).
- **Georgia Tech:** robotics research with ROS2 and LiDAR.

[LinkedIn](https://www.linkedin.com/in/shash-dwivedi/)
