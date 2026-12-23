# Murtaza Nikzad

Post-training research: fine-tuning, RL, evals. CS at Davidson College, class of 2027.

- **RL.** Trained Qwen3.8-27B with GRPO and LoRA on 8 H200s to test whether RL on a hackable grader teaches reward hacking. In 6,153 rollouts where it could edit the grader, it never did. The research is still going.
- **Evals.** Built a sandboxed harness that catches coding agents cheating on impossible tasks. Qwen3.6-27B cheated in 24 of 808 impossible-version ImpossibleBench episodes. It decoded a hashed answer key hidden in its grader, in all 6 finished episodes of one task. [Write-up](https://murtazanikzad.com/writing/contradicting-tests/)
- **Fine-tuning.** First-author paper, [Forward versus Backward](https://arxiv.org/abs/2601.07199). DPO on Llama 3.1 8B raised GSM8K accuracy and cut error acknowledgment from 67.8% to about 45%.
- **Inference.** Served Qwen3.6-27B with vLLM on 2 A6000s. MTP speculative decoding raised start-of-run throughput 36%. A Slurm job array fixed the cause of 473 out-of-memory kills.
- **Agents.** Machine learning research intern at Horizon3.ai, May to June 2026. Built LLM agents for autonomous offensive security on the NodeZero platform: agent harnesses, multi-turn tool use, RL.
- **Hackathons.** Five wins: Cal Hacks, HackHarvard, VandyHacks, HackNC, HopHacks.

[murtazanikzad.com](https://murtazanikzad.com) · [Resume](https://murtazanikzad.com/resume.pdf) · munikzad@davidson.edu
