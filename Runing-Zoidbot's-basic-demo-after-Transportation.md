# DEPRECATED: Update coming soon...

first check the `./baxter.sh` script is working properly, this can be done by running it and then running `rviz`. If something is not working check *your_ip* field in the `baxter.sh` script.

* if arms are *tucked in* (in transportation mode) run: 
    * `rosrun baxter_tools enable_robot.py -e`
    * `rosrun baxter_tools tuck_arms.py -u`

* to run the demo run:
    * `rosrun zoidbot_tools start.sh`

* to run skeleton tracker (remember to run `cd ~/baxter_ws; ./baxter.sh` on each terminal):
    * in a new terminal run: `roslaunch zoidbot_tools camera.launch`
    * in a new terminal run: `rosrun openni_tracker openni_tracker _camera_frame_id:=xtion_camera_depth_frame`
    * *note*: to create new windows on tmux: `Ctrl+b + c`
    * *note2*: to split a window on tmux: `Ctrl+b + "` or `Ctrl+b + %`

* to visualise skeleton tracker:
    * in **rviz** select tf and remove all unnecessary frames
