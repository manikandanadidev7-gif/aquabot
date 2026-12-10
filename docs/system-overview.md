# AquaBot — System Overview

## Purpose
AquaBot explores a small-scale smart system for detecting and collecting waste in aquatic environments.

## System Modules
1. **Sensing:** IR sensor detects the presence of an object in the sensing zone.
2. **Imaging:** ESP32-CAM captures an image of the detected object.
3. **Control:** Arduino coordinates the sensor inputs and the collection/sorting hardware.
4. **Collection:** The mechanical collection unit moves an item into the prototype's storage area.
5. **Segregation:** A sorting mechanism may route items into separate compartments when a reliable classification method is available.

## Key Design Clarification
Object detection is not the same as material classification. The IR sensor can be used for presence detection, but it does not identify organic versus inorganic material by itself. Describe the classification method accurately in the final submission.

## Suggested System Diagram
```text
Object enters sensing zone
          |
       IR sensor
          |
     Arduino control
       /       \
ESP32-CAM     Collection unit
 image input       |
       \       Sorting mechanism
        \          |
      Classification result
                  |
        Designated compartment
```

Replace this conceptual diagram if your final wiring or software architecture is different.
