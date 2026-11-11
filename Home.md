Welcome to the NVBlink-Peertube-NVIDIA-Transcoding wiki!

This peertube plugin is based on the deprecated, abandoned original nvenc transcoding plugin, with several enhancements/updates. 
It was written by a human, as the AI/llms I tried just couldn't seem to figure out the plugin development process for peertube. 

The logic is pretty simple to allow parallel usage of multiple gpus, the user enters the number of gpus to use for transcoding, and the plugin dynamically chooses one of those gpus for each transcoding job that's created. 

There may be further iterations of this tool developed, and I anticipate the basic structure and logic to remain the same along further developments. 

Feedback is encouraged, and let me know if you experience issues with the plugin so I can fix any bugs or account for any hardware differences that have been unforeseen up until this point. 
