# Agentic Trajectory Synthesis Rather Than Capture

Author: Chong Zhang chong.zhang@ai.ethz.ch

Note: 
This blog is not peer reviewed and contains a lot of unverified assumptions.

### Cite this blog
If it really inspires you.
```bibtex
@article{zhang2026agentic,
  title={Agentic Trajectory Synthesis Rather Than Capture},
  author={Zhang, Chong},
  journal={https://github.com/zita-ch/techblogs/blob/main/2026-12-07-Agentic%20trajectory%20synthesis%20rather%20than%20capture.md},
  year={2026},
}
```

### The bait of "we can cheat"

When we build humanoids and dexterous hands, we hope they will reach a capability level similar to our own. How to control such high-dimensional systems then becomes an open question. In the old days, we brute-forced every task with reinforcement learning, but that now seems hard to scale.

So we started to think about other ways, and we started to think about data. We believe reference data can greatly ease exploration (i.e., to cheat), and it naturally defines tracking as a task, so we use it as System 0. An ecosystem then emerged: mocap human motion datasets, human video capture, scene reconstruction, object capture, and so on. These data have unlocked many possibilities: we see SONIC [1] and SuperMimic [2] for tracking; humanoid parkour, such as PHP [3], ACP [4] and MGMT [5]; and dexterous hand–object interaction, such as GALATEA [6] and KinoGen [7]. We also get large datasets, such as bones-seed.

However, this road may not have a clear end. Once humans interact with the environment, the coupling between the two becomes an issue. For example, large-scale human–object interaction datasets are rare. Mocap datasets contain far more flat-ground motions than motions on terrain, and they often lack a terrain mesh. Even if you can reconstruct the scene or object together with the human very well (technically challenging, and extremely so from video), you are still not done: you need to retarget the motion to the robot (tough job!) and refine the reference until it is dynamically feasible. On top of that, every new scene means physically setting up that scene. These may sound like random complaints, but they all point to the same thing: **we do not yet have enough high-quality human data, and getting it is non-trivial**. This gap has also sparked a lot of discussion about whether S0 should include perception. Frontier works such as PGMT [8] and GigaBrain-WBC-0.5 [9] show some progress, but they also face clear limitations, because they are caught halfway between avoiding the problem and working around it with data tricks.

### TO as DATA Source

So you may ask: if we need the data, what else can we do?
Think about TO -- **trajectory optimization**, represented by recent works such as FARO [10] and MotionDisco [11]. This kind of approach has existed in the community for decades, from the QPs running on the earliest humanoids to today's WBC references.

I know some will complain: TO depends heavily on the initial guess and constraint setup, and it is super slow and tedious to tune. But -- my friends, we are in the AGENT era! Born from human priors, agents know how to set up the scene, how to make an initial guess, and how to set the critical constraints. More importantly, they can read the results and improve. So if you have a reference video or a language instruction, you can just make a wish to Claude/Gemini/Codex and hope your agent ships it. This works because the agent can not only tune the optimization the way human engineers do, but also analyze the data along the way, with much higher processing bandwidth. It can also skip the problematic retargeting, especially for human–environment interaction, and land directly on the robot's kinodynamics. The only thing is, you need to properly describe what you want.

So, for robots in a rigid-body world, agentic TO might be the next trend for quickly shipping data. Wish for whatever you want, and agents may be able to do it.

### That's it?
NO. We can do more. As simulation advances, we may not need full dynamics optimization for all things; instead, we can sample and iterate, especially in highly abstracted or logic-focused environments. For example, we can let agents arrange high-level stuff, while other components handle the low-level execution. This is less TO and more **trajectory synthesis**. A good example is Cléo [12]. In general, as simulation keeps improving, we will see better scaling.

Another point: we may no longer need to cheat. Agentic trajectory synthesis can be applied not only to humanoids and dexterous hands, but also to other embodiments, such as other legged robots, grippers, and tri-finger hands. Overall, I see a bright future. In the future, our research should not be about how to build a clean synthesis pipeline (although I think we currently still need to keep things clean), but simply about how to make agents generate better data.



### References

[1] Z. Luo, Y. Yuan, T. Wang, et al., "SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control," *Science Robotics*, 2026. [arXiv:2511.07820](https://arxiv.org/abs/2511.07820)

[2] Q. Liao, Y. Shao, J. Long, K. Zakka, R. Horowitz, P. Abbeel, K. Sreenath, "SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model," *CoRL*, 2026. [arXiv:2610.28480](https://arxiv.org/abs/2610.28480)

[3] Z. Wu, X. Huang, L. Yang, et al., "Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching," *RSS*, 2026. [arXiv:2602.15827](https://arxiv.org/abs/2602.15827)

[4] J. He, K. Wen, C. Zhang, et al., "Humanoid Mobility via Attention-based Contacts," arXiv, 2026. [arXiv:2610.31608](https://arxiv.org/abs/2610.31608)

[5] Z. Zhang, K. Wen, M. Xu, et al., "Learning Whole-Body Humanoid Locomotion via Motion Generation and Motion Tracking," arXiv, 2026. [arXiv:2604.17335](https://arxiv.org/abs/2604.17335)

[6] T. Wu, B. An, S. Zhao, et al., "Grounding Generated Video Plans in Simulation Towards Versatile Dexterous Controllers," arXiv, 2026. [arXiv:2609.10050](https://arxiv.org/abs/2609.10050)

[7] Q. Wu, L. Zhao, S. Hahn, et al., "KinoGen: Customizable Humanoid Loco-Manipulation References via Kinematically Grounded Video Generation," arXiv, 2026. [arXiv:2610.20552](https://arxiv.org/abs/2610.20552)

[8] H. Li, P. Li, Y. Tao, et al., "PGMT: Perceptive General Motion Tracking for Humanoid Robots," arXiv, 2026. [arXiv:2609.08511](https://arxiv.org/abs/2609.08511)

[9] Z. Cheng, T. Tang, J. Lan, et al., "GigaBrain-WBC-0.5: A Behavior World Model for Robust Humanoid Whole-Body Tracking with Environment Interaction," arXiv, 2026. [arXiv:2608.18234](https://arxiv.org/abs/2608.18234)

[10] M. Ciebielski, S. Omar, A. Johnson, M. Khadiv, "FARO: Feasibility-Aware Robot Motion Optimization," arXiv, 2026. [arXiv:2607.18362](https://arxiv.org/abs/2607.18362)

[11] I. Taouil, M. Ciebielski, S. Omar, et al., "MotionDisco: Motion Discovery for Extreme Humanoid Loco-Manipulation," arXiv, 2026. [arXiv:2606.06139](https://arxiv.org/abs/2606.06139)

[12] J. Zhang, W. Xiao, Z. Wang, et al., "Cléo: From Robot-Use To Robot-Dev Agents," arXiv, 2026. [arXiv:2612.07934](https://arxiv.org/abs/2612.07934)
