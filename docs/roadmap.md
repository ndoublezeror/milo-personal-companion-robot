# MILO Development Roadmap

## Project Approach

MILO will be developed incrementally. Each sprint should produce a working, testable result.

Sprint duration is approximately two weeks, but may be adjusted based on available time and complexity.

## Phase 1: Foundation and Digital Brain

### Sprint 0: Project Foundation
- Organize repository and documentation.
- Define project requirements.
- Define system architecture.
- Prepare development environment.

**Milestone:** Project is ready for development.

### Sprint 1: Digital Brain
- Create Python application structure.
- Implement configuration and logging.
- Build a text-based command interface.
- Add basic user settings.

**Milestone:** MILO can start, receive commands, and respond.

### Sprint 2: Routine Engine
- Create task and schedule models.
- Implement recurring tasks.
- Build reminder scheduler.
- Add task completion and rescheduling.
- Store data locally.

**Milestone:** MILO can manage a simulated daily routine.

## Phase 2: Personal Assistance

### Sprint 3: Islamic Routine Support
- Add prayer timetable integration.
- Configure location and time zone.
- Add Quran and adhkar routines.
- Support user preferences.

**Milestone:** Islamic reminders work using configurable schedules.

### Sprint 4: AI Conversation and Planning
- Integrate AI conversation.
- Convert natural-language requests into structured tasks.
- Handle ambiguous requests.
- Require confirmation for important changes.

**Milestone:** MILO can understand requests and help organize plans.

### Sprint 5: Health, Fitness, and Nutrition
- Add walking reminders.
- Add workout scheduling and tracking.
- Add rest and recovery guidance.
- Suggest recipes from user-provided ingredients.

**Milestone:** MILO supports basic wellness routines.

### Sprint 6: Cleaning and Productivity
- Add room-based cleaning checklists.
- Add study and work planning.
- Add focus sessions and breaks.
- Add daily review and next-day planning.

**Milestone:** MILO can help organize household and productivity routines.

## Phase 3: Personality and Interaction

### Sprint 7: Voice and Personality
- Add speech recognition.
- Add text-to-speech.
- Add greetings and conversational responses.
- Design expressive display states.
- Add microphone and privacy controls.

**Milestone:** MILO can interact through voice and a basic expressive interface.

## Phase 4: Physical Robot

### Sprint 8: Hardware Prototype
- Select and document components.
- Assemble chassis and wheels.
- Integrate motors and motor driver.
- Connect local microcontroller.
- Implement basic controlled movement.

**Milestone:** MILO's physical prototype can move under controlled conditions.

### Sprint 9: Sensors and Safety
- Integrate obstacle sensors.
- Implement movement limits.
- Add emergency stop.
- Test sensor failures and safe stopping.

**Milestone:** MILO can move with tested safety protections.

### Sprint 10: System Integration
- Connect the main computer and microcontroller.
- Integrate reminders, voice, display, and movement.
- Add battery monitoring.
- Test communication failures.

**Milestone:** Digital MILO and physical MILO operate together.

### Sprint 11: Navigation and Reliability
- Test navigation in a defined indoor area.
- Improve obstacle avoidance.
- Explore charging-station return.
- Test recovery and reliability.
- Document known limitations.

**Milestone:** MILO completes a basic indoor companion routine with minimal intervention.

## Initial Release Target: MILO v0.1

A software-only simulation that can:
- Load user settings.
- Manage tasks and reminders.
- Run a daily schedule.
- Track completion.
- Save data between restarts.
- Operate without physical hardware.

## Definition of Done

A task or sprint is complete when:
- Its acceptance criteria pass.
- Relevant tests pass.
- Documentation is updated.
- Changes are integrated.
- No unresolved critical safety issue remains.

## Roadmap Note

This roadmap is a working plan. Sprint scope and hardware choices may change as we learn, test, and refine MILO.
