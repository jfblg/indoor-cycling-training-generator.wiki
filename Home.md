Welcome to the indoor-cycling-training-generator wiki!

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
 
