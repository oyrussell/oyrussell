# Hi, I'm Owen Russell

I'm a Cyber Software Engineer II at Lockheed Martin. I work on Linux infrastructure, build automation and defensive cybersecurity. Outside work, I build AI coding agents and real-time trading systems, and run open-weight models on local hardware.

## What I'm working on

**Autonomous coding agent pipeline** (private for now)
- Turns GitHub issues into tested pull requests that I review and merge
- A separate review agent re-runs the tests, flags defects and sends work back to be fixed
- The pipeline runs the tests itself, so it never relies on a model saying they passed
- Runs on Claude and self-hosted models (Gemma 4, Qwen 3.6) through llama.cpp

**Real-time prediction market arbitrage system** (private)
- Watches live prices across markets and acts when the same outcome is priced differently
- Sub-second median time from signal to order
- Sizes positions by available liquidity, enforces exposure limits, and halts if a hedge fails
- Built with Python, SQLite and Linux

## Public projects

- [tree-walk-interpreter](https://github.com/oyrussell/tree-walk-interpreter): an interpreter for the Lox language, written in Python with Gabe Kroeger and based on [Crafting Interpreters](https://craftinginterpreters.com/)

## Tools I use

- **Languages:** Python, Bash, TypeScript, JavaScript, C, C++, Java, SQL
- **Infrastructure:** Linux (RHEL 8), Ansible, Podman, Kubernetes, VMware ESXi/vSphere, AWS, GitLab CI
- **AI:** Claude Code, llama.cpp, agent workflows, self-hosted open-weight models

## Contact

[LinkedIn](https://www.linkedin.com/in/oyrussell/)
