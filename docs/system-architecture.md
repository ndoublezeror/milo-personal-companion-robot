# MILO System Architecture

## 1. Overview

MILO will use a modular architecture that separates AI reasoning, daily routine management, user interaction, and physical robot control.

The system will initially run in software simulation. Hardware components will be integrated gradually.

## 2. Main Components

### 2.1 User Interface
Responsible for:
- Text interaction in the initial version.
- Future voice interaction.
- Future expressive display.
- Showing schedules, reminders, and task status.

### 2.2 AI Assistant
Responsible for:
- Understanding natural-language requests.
- Helping create and organize plans.
- Answering user questions.
- Converting requests into structured actions.

The AI shall not directly control motors or bypass safety checks.

### 2.3 Routine Engine
Responsible for:
- Daily schedules.
- Recurring tasks.
- Reminder timing.
- Task completion.
- Routine persistence.

Core routine functions should operate without an internet connection.

### 2.4 User Settings
Responsible for storing:
- Wake-up preferences.
- Time zone and location settings.
- Reminder preferences.
- Voice and personality preferences.
- Routine configuration.

Sensitive credentials shall be stored separately from ordinary settings.

### 2.5 Robot Controller
A future local microcontroller, such as an ESP32, will manage:
- Motor commands.
- Sensor readings.
- Movement limits.
- Emergency stop behavior.

The controller must remain independent of AI availability.

### 2.6 Safety Layer
Responsible for:
- Validating movement commands.
- Enforcing speed and movement limits.
- Stopping when required sensors fail.
- Preventing unsafe movement.

Safety checks must not depend on the AI service.

## 3. Communication Flow

1. The user gives MILO a request.
2. The user interface receives the request.
3. The AI interprets it when AI assistance is needed.
4. The routine engine or another approved module handles the action.
5. The system validates the action.
6. The user receives a response or status update.

For physical movement, commands must pass through the safety layer and local robot controller.

## 4. Initial Software Architecture

The first version will contain:

- Application entry point
- Configuration module
- Task and schedule models
- Routine engine
- Reminder scheduler
- Text command interface
- Local data storage
- Logging
- Automated tests

## 5. Future Hardware Architecture

The planned hardware system may include:

- Raspberry Pi-class Linux computer
- ESP32-class microcontroller
- Motor driver and motors
- Obstacle sensors
- Battery and power management
- Microphone and speaker
- Display
- Charging station

Hardware choices remain provisional until requirements and testing justify them.

## 6. Failure Handling

- If internet access fails, local routines should continue.
- If the AI service fails, basic commands and reminders should remain available.
- If communication with the robot controller is lost, movement must stop safely.
- If a safety sensor reports invalid data, the robot must enter a safe state.

## 7. Architecture Principle

MILO's intelligence may help decide what to do, but local safety systems decide what the robot is physically allowed to do.
