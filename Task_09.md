 Task_09

**** Architecture Diagram (Logical Flow) ****

# Test Script (Python)
        ↓
# Selenium WebDriver
        ↓
# Browser Driver (Gecko Driver / Chrome Driver)
        ↓
# Real Browser (Firefox / Chrome / Edge)
         ↓
# Browser Rendering

**** Selenium WebDriver****
# Converts your test commands into JSON format
# Sends them to the browser driver
# Uses W3C WebDriver Protocol

**** Browser Driver****
# Chrome → Chrome Driver
# Firefox → Gecko Driver
# Edge → Edge Driver
# Acts as a bridge
# Receives JSON commands
# Translates into browser-understandable instructions

**** Browser****
# Executes the command
# Interacts with Document Object Model (DOM)
# Sends response back

**** Browser → Browser Driver → WebDriver → Test Script****
# Python scripts sends request to Selenium
# Selenium converts to JSON
# GeckoDriver receives JSON
# Firefox opens the URL
# Response sent back
# Selenium confirms success

# selenium 3 - uses JSON Wire Protocol
# ****Test → WebDriver → JSON Wire Protocol → Browser Driver → Browser****

# selenium 4 -No JSON Protocol
# ****Test → WebDriver → W3C WebDriver Protocol → Browser Driver → Browser****

# Selenium WebDriver follows a client-server architecture where test scripts
# send commands through WebDriver to browser drivers using the W3C protocol,
# which then communicate with the browser to perform actions and return responses.

#**** Significance of Python Virtual Environment(venv)****
# Its own Python interpreter
# Its own installed packages without affecting the global Python installation
# Its own dependencies and versions,ensuring dependencies for one project do not interfere with other
# It is easy to share of projects with others,without worrying about dependencies


