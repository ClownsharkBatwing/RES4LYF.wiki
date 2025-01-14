## FluxGuidanceDisable
Use this node in-line with your loader nodes. When set to "true", it will disable guidance with Flux (and coincidentally, it works with Hunyuan video as well). This is important when using CFG and/or de-distilled models.
![image](https://github.com/user-attachments/assets/ad48185a-1cba-4905-9d3d-5d25de5fb5dc)
## ModelSamplingAdvancedResolution

Use this for setting the "shift" parameter for models such as Flux, SD3.5, and Auraflow. It also has an option for setting the scaling for the shift: by default, Flux uses exponential, and SD3.5 uses linear, but exponential appears to perform quite well with SD3.5 too.
The default parameters work particularly well with the "beta57" scheduler included with RES4LYF. (Equivalent to the BetaScheduler node with alpha = 0.5, and beta = 0.7).

![image](https://github.com/user-attachments/assets/39d5c4fb-a3b8-4aeb-8e97-e852ba687d6b)
