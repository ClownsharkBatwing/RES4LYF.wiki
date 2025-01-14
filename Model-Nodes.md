## FluxGuidanceDisable
Use this node in-line with your loader nodes. When set to "true", it will disable guidance with Flux (and coincidentally, it works with Hunyuan video as well). This is important when using CFG and/or de-distilled models.
![image](https://github.com/user-attachments/assets/4fce9bc7-7141-4821-ba72-ef4f59f7c049)

## ModelSamplingAdvancedResolution

Use this for setting the "shift" parameter for models such as Flux, SD3.5, and Auraflow. It also has an option for setting the scaling for the shift: by default, Flux uses exponential, and SD3.5 uses linear, but exponential appears to perform quite well with SD3.5 too.
The default parameters work particularly well with the "beta57" scheduler included with RES4LYF. (Equivalent to the BetaScheduler node with alpha = 0.5, and beta = 0.7).

![image](https://github.com/user-attachments/assets/e3e7d3c4-1192-4d6a-a4dc-ea22f0fb3cb1)

