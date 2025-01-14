## FluxGuidanceDisable
Use this node in-line with your loader nodes. When set to "true", it will disable guidance with Flux (and coincidentally, it works with Hunyuan video as well). This is important when using CFG and/or de-distilled models.

## ModelSamplingAdvancedResolution

Use this for setting the "shift" parameter for models such as Flux, SD3.5, and Auraflow. It also has an option for setting the scaling for the shift: by default, Flux uses exponential, and SD3.5 uses linear, but exponential appears to perform quite well with SD3.5 too.

