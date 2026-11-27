# Automotive Instrument Panel Cluster (IPC) on Embedded Linux

**Technologies:** C++, Qt/QML, Embedded Linux, Yocto, Raspberry Pi 3

## Overview

Developing an automotive Instrument Panel Cluster (IPC) HMI application using Qt/QML and C++ on an Embedded Linux platform. The application displays vehicle information through interactive UI components, with C++ backend integration and dynamic data management.

## Key Features

- Develop automotive HMI interfaces using Qt/QML.
- Implement C++ backend components and integrate with QML using Qt Signal-Slot.
- Manage dynamic vehicle information using `QAbstractListModel`.
- Build and customize Embedded Linux images using Yocto Project.
- Cross-compile, deploy, and debug applications on Raspberry Pi 3.

## System Architecture

```text
Vehicle Information
        |
   C++ Backend
        |
  Qt Signal-Slot
        |
   QML Interface
        |
    IPC HMI
        |
  Raspberry Pi 3
  Embedded Linux
      (Yocto)
```

## Technologies

- **Programming:** C/C++
- **Framework:** Qt/QML
- **Architecture:** Model-View, QAbstractListModel
- **Platform:** Raspberry Pi 3, Embedded Linux
- **Build System:** Yocto Project, BitBake
- **Tools:** Git, Linux
