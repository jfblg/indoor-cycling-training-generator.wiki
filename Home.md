Welcome to the indoor-cycling-training-generator wiki!

This is my hobby project. I'd like to describe how this project started. 2 years ago I bought smart bike trainer. In the beginning, I trained without any plan, later I started to follow more structured training. To do that I subscribe to paid subscription service https://www.trainerroad.com/. This service generates a training plans for the specific goal you set and the plan addapts as follow it based on your feedback. For example, if you report that you are sick, it will skip some planned trainig sessions and lower intensity on the next one. It's more advanced that just that and in my opinion they provide very valuable targeted training if you are motivated to follow it. Which was not 100% what I could do because of other circumstances. Therefore I cancelled my subscription. On the other hand, I still wanted to have similar training plan. It is OK for me to not have AI assistance and decide on my own how much I reduce my trainings. Because I have some understaing of computers and I can also code a little but (but even better with AI) I quickly realized that it must not be so complicated do create my own trainings. I also have Garmin Edge 830. This device can be paired with the smart bike trainer in so called ergo mode. In the ergo mode, the garmin edge device "dictates" how much resistance the smart trainer should do...

---

My goal is to implement a tool which can generate .fit file for Garmin Edge device.
The .fit file may serve multiple purposes. I target the 'workout' for indoor cycling. I want to use the tool generate structured workouts with multiple "steps" of different "custom" wattage. The watts can be absolute or % of FTP. 

The motivation for implementing this tool are:
- the fact that I can't edit my FTP value in connect.garmin.com manually and thus, can't define indoor cycling workouts using the custom power in %FTP. I could define absolute values in watts in the workouts via connect.garmin.com. However personal FTP value changes, and I want to have adjustable workouts and I want to avoid manual editing of workouts on the connect.garmin.com, everytime my FTP changes. Note, that the FTP value detected by garmin is far higher than my actual FTP detected other services like trainerroad. My personal feeling is that the garmin's FTP value is too high for me, which result into too intensive trainings.

Planned project improvements:

   1. Interactive Workout and Plan Creation:
      Currently, creating workouts and training plans requires manually editing YAML files. This can be difficult for users who are not familiar with this format. I suggest creating a web-based interface where users can:
       * Create new workouts with a graphical editor.
       * Build training plans by selecting from a list of existing workouts.
       * Set their FTP and other parameters through a simple form.
      This would make creating and customizing training plans much more accessible.

   2. Flexible Training Plan Generation:
      The current script is hardcoded to generate a specific training plan (week1.yaml). To generate a different plan, the user has to edit the main.py file. I suggest adding command-line arguments to main.py to allow users to:
       * Specify the training plan to generate (e.g., python main.py --plan ftp_increase_1month/week2.yaml).
       * Set their FTP directly from the command line (e.g., python main.py --ftp 250), which would make it easier to adjust for different users without editing the plan file.

   3. Enhanced Workout Visualization:
      The current visualization is good, but it could be more informative. I suggest enhancing the visualizer to:
       * Show a summary of each workout, including total duration, average power, and a description of its goal.
       * Color-code the graph based on training zones (e.g., Endurance, Tempo, Threshold, VO2 Max) to provide a better at-a-glance understanding of the workout's intensity.
       * Make the graph interactive, so users can hover over it to see the exact power and time at any point.
 
