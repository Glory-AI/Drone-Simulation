# Drone-Simulation
This repository shows some of the commands I used and implemented while working with PySimverse and PyCharm and Python3.13

Note: This process was adopted for the freeCodeCamp YouTube video on drone programming

## DOWNLOADS
* Python 3.13
* PyCharm
* PySimverse
* Cursor

  In pycharm, ensure to select the rught interpreter and make it peoject venv to ensure that all packages are installed in your virtual environment.
  Install pysimverse in the environment tejn create a new putjon file, all in PyCharm.
  To check if PySimverse is installed, run
  ```python
  from pysimverse import Drone
  ```
  It would indicate exit statua 0 if successful.


  ## Creating a Drone Object
  To create a drone object, there has to be initialization:

  ```python
  drone = Drone()
  ```
  To connect to the drone , run the command below, ensure that PySimverse is opened in the background or side by side with PyCharm.

  ```python
  drone.connect()
  ```

  ## Running Commands on the Drone
  To make the drone follow a command or make a movement, methods will be given to the object drone that was created earlier. Examples of auch movement: forward, upward etc.

   ```python
   drone.take_off()
   #this is also part of the start process as it puts the drone in action
   ```

   The code below explains the full process to implementing the upward and downward movement of a drone, which when run, will reflect in the Pysimverse simulation environment.

  ```python
  from pysimverse import Drone
  import time

  #initializing...
  drone= Drone()
  drone.connect()
  drone.take_off()
  time.sleep(3)

  #main command block
  drone.move_down(30) #the 30 heee is the distance in cm for th drone to move in the soecified direction
  time.sleep(2) #delay
  drone.move_up(40)
  time.sleep(2) #delay


  #flight end block
  drone.land()
  time.sleep(1)
  ```
