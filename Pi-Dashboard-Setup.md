Unrelated directly to this project, here is how to set up a raspberry pi to auto startup into a browser and setup PIR control.

Autostart settings:

`nano ~/.config/autostart/chromium-kiosk.desktop`

Contents: 
`[Desktop Entry]`
`Type=Application`
`Name=Chromium Kiosk`
`Exec=chromium --kiosk --noerrdialogs --disable-infobars --incognito http://<url>:3000/smart-mirror`
`# Exec=firefox-esr --kiosk http://<url>:3000/smart-mirror`
`X-GNOME-Autostart-enabled=true`

PIR Control
`nano pir_display.py`

Contents:
`import RPi.GPIO as GPIO`
`import time`
`import subprocess`

`# ----------------------------`
`# CONFIG`
`# ----------------------------`
`PIR_PIN = 22       # GPIO pin connected to PIR output`
`TIMEOUT = 60       # seconds of inactivity before turning display off`
`HDMI_STATUS_FILE = "/sys/class/drm/card0-HDMI-A-1/status"`

`# ----------------------------`
`# GPIO SETUP`
`# ----------------------------`
`GPIO.setmode(GPIO.BCM)`
`GPIO.setup(PIR_PIN, GPIO.IN)`

`# ----------------------------`
`# DISPLAY CONTROL FUNCTIONS`
`# ----------------------------`
`def display_off():`
    `"""Turn display off by dropping HDMI signal."""`
    `try:`
        `subprocess.call(f"sh -c 'echo off > {HDMI_STATUS_FILE}'", shell=True)`
        `print("Display turned OFF")`
    `except Exception as e:`
        `print(f"Failed to turn display off: {e}")`

`def display_on():`
    `"""Turn display on using the manual method that works on Pi 2 + FKMS."""`
    `try:`
        `# Small delay to ensure driver is ready`
        `time.sleep(0.1)`
        `subprocess.call(f"sh -c 'echo on > {HDMI_STATUS_FILE}'", shell=True)`
        `print("Display turned ON")`
    `except Exception as e:`
        `print(f"Failed to turn display on: {e}")`

`# ----------------------------`
`# MAIN LOOP`
`# ----------------------------`
`last_motion = time.time()`
`screen_on = True`

`try:`
    `while True:`
        `motion = GPIO.input(PIR_PIN)`

        `if motion:`
            `last_motion = time.time()`
            `if not screen_on:`
                `display_on()`
                `screen_on = True`

        `# Turn off display if timeout exceeded`
        `if screen_on and (time.time() - last_motion > TIMEOUT):`
            `display_off()`
            `screen_on = False`

        `time.sleep(0.5)`

`except KeyboardInterrupt:`
    `GPIO.cleanup()`
    `print("\nExiting PIR display script.")`

`sudo nano /etc/systemd/system/pir-display.service`

Contents:
`[Unit]`
`Description=PIR Motion Display Control`
`After=multi-user.target`

`[Service]`
`ExecStart=/usr/bin/python3 /home/<username>/pir_display.py`
`Restart=always`
`User=root`
`WorkingDirectory=/home/<username>`
`Environment=TERM=linux`

`[Install]`
`WantedBy=multi-user.target`

Make Executable:
`sudo chmod +x /home/<username>/pir_display.py`
Enable:
`sudo systemctl daemon-reload`
`sudo systemctl enable pir-display.service`


Download additional fonts
`sudo apt install -y fonts-font-awesome fonts-noto fonts-noto-color-emoji ttf-mscorefonts-installer `