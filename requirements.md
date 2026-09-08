# NetWatch Requirements Specification

## Project Overview

NetWatch is a lightweight network monitoring application that scans a
local network for reachable devices and records information about their
availability.

## Project Goal

The goal of NetWatch is to allow users to identify devices on a local
network and track when those devices are online or offline.

## Functional Requirements

FR-1: The system shall allow the user to specify a network or IP range to scan.

FR-2: The system shall identify devices that are currently reachable on the specified network.

FR-3: The system shall record the most recent date and time each detected device was seen online.

FR-4: The system shall display the total number of devices currently detected as online.

FR-5: The system shall display the IP address and hostname of each detected device.

## Non-Functional Requirements

NFR-1 — Security/Safety: The system shall perform network discovery without attempting to authenticate to, modify, or access files or other private data on detected devices.

NFR-2 — Performance: The system shall scan a typical small local network within a reasonable amount of time while maintaining reliable device detection. A measurable performance target will be established after initial testing.

NFR-3 — Usability: The system shall present scan results in a clear and readable format with consistently labeled device information.

## Constraints

C-1: NetWatch must be implemented primarily in Python.

C-2: NetWatch must run as a command-line application for the MVP.

C-3: NetWatch must store persistent device information locally.

C-4: NetWatch must only be used to scan networks that the user is authorized to scan.

C-5: The MVP must remain small enough to be developed and tested by one developer.

C-6: NetWatch must use a SQL-based relational database for persistent data storage.

## Out of Scope

The following features are outside the scope of the NetWatch MVP:

OS-1: NetWatch shall not access user accounts, login credentials, private files, personal activity, or other private information on detected devices.

OS-2: NetWatch shall not include graphical interfaces, animations, or other visual components. The MVP shall use a command-line interface.

OS-3: NetWatch shall not support complex or enterprise-scale network environments. The MVP will focus on small local IPv4 networks.
