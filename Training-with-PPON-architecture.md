Tips:

- The training strategy on the paper was:

     *COBranch: lr =  2e−4, decreased by the factor of 2 for every 1000 epochs (1.38e+5 iterations)

     *SOBranch: λ = 1e+3, lr = 1e−4 and halved at every 250 epochs (3.45e+4iterations) 34.5k

     *POBranch: η = 5e−3,  lr = 1e−4 and halved at every 250 epochs (3.45e+4iterations) 34.5k

     Using pretrained models, this strategy is not efficient, as models will stop changing too fast. The JSON currently has 
     the original parameters to replicate the paper, but a configuration with: ``, "lr_gamma": 0.9, "lr_step_sizes": [2000, 
     1000, 1000]`` can yield better results. Also, its possible to try adding more intermediate restarts inside each phase.

- Changing the scheduled restarts after starting training is not possible at the moment. I'm testing a modification for that, but will not commit it until after testing a bit more. If those have to be changed, it's better to restart training with the same configuration.

- The phases configuration is made using the "train_phase", "phase1_s", "phase2_s" and "phase3_s" parameters. The first one can be used to define from which phase to start training (1, 2 or 3), the other three define at what iteration that phase stops training and changes to the next one. If a phase is to be skipped (for example, skipping phase 1), "train_phase" has to be set to the starting phase (ie 2) and the phases to skip (like "phase1_s") to -1. The phase changes should be coordinated with the learning rate restarts with "lr_step_sizes".

- By default, PPON uses patch size of 192, but it's possible to change to 128 if the VGG model is also changed to 128. I have a beta test for patch size of 256, if you have a GPU with good VRAM and want to test it, let me know. 
