# Manipulation of model files

Once the model is spun up you will have 10 or 20-year chunks of model run in 128 tiles, with either yearly or monthly data. 

The yearly data is useful for spin up diagnostics and internal variability, but for Reynolds decomposition we time-averaged outputs.

Here we can use tools provided by MITgcm to stitch the tiles together and NCO tools to put our output into a useful format. I will then suggest a directory structure complementary to the tools I developed for analysis but not necessary. 