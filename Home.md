Welcome to the indoor-cycling-training-generator wiki!

My goal is to implement a tool which can generate .fit file for Garmin Edge device.
The .fit file may serve multiple purposes. I target the 'workout' for indoor cycling. I want to use the tool generate structured workouts with multiple "steps" of different "custom" wattage. The watts can be absolute or % of FTP. 

The motivation for implementing this tool are:
- the fact that I can't edit my FTP value in connect.garmin.com manually and thus, can't define indoor cycling workouts using the custom power in %FTP. I could define absolute values in watts in the workouts via connect.garmin.com. However personal FTP value changes, and I want to have adjustable workouts and I want to avoid manual editing of workouts on the connect.garmin.com, everytime my FTP changes. Note, that the FTP value detected by garmin is far higher than my actual FTP detected other services like trainerroad. My personal feeling is that the garmin's FTP value is too high for me, which result into too intensive trainings.

Ideas:
Workouts are define in yaml files -> easy to read, edit
Yaml file can contain multiple workouts -> I can define whole week or month of training in one file. -> "training file" term will be used to specify that. 
A workout can specify either absolute of % FTP. 
Personal FTP value is defined in the top of the yaml file and is required if %FTP is used. 

Training file YAML structure:
```
ftp: 250

``` 
 
