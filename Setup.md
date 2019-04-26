# Traffic Light System Wiki

## Setup

### Hardware Setup

1\. Set up the Raspberry Pi in headless mode. _Follow this guide [here](https://caffinc.github.io/2016/12/raspberry-pi-3-headless/)._

2\. Connect to the Raspberry Pi using PuTTY or any other SSH software.

3\. Install `git`,`python3`,`python3-pip`, and `screen`:

  ```bash
  sudo apt-get update
  sudo apt-get upgrade
  sudo apt-get install git python3 python3-pip screen
````

1. Clone this repository:

  ```bash
  git clone https://github.com/mitgobla/Traffic-Improvement TrafficImprovement
  cd TrafficImprovement
  ```
2. Install the required Python modules in `requirements.txt`:

  ```bash
  cd Traffic-Light-Management
  sudo python3 -m pip install -r requirements.txt
  ```

## Software Setup



1. Find out the IP address of the Raspberry Pi. Record it for use later.

  ```bash
  hostname -I
  ```

2. Create a new screen instance so the code can run after you have disconnected.

  ```bash
  screen bash
  # You should now be on a blank terminal
  ```

3. Simply run `main.py` using Python.

  ```bash
  # Make sure you're in the Traffic-Light-Management directory.
  python main.py
  ```

4. You should see this output in terminal:

  ```bash
  # ...
  Debugger PIN: XXX-XXX-XXX
  Running on http://0.0.0.0:80/ Press (CTRL+C to quit)
  ```

5. On a web browser on a device that is connected to the same network as the Raspberry Pi, navigate to the IP address you recorded earlier (the IP address of the Raspberry Pi).
6. The web interface to configure the simulation should appear.
