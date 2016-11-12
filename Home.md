# giri wiki pages

## Vision

The giri system provides all the functionalities that a general purpose dripping or sprinkler irrigator system has to provide in a small farm.

It has a central control system, which makes the system autonomously work, 
and makes possible to remotely supervise and control its working via a web-based user interface.

The system implements a generic platform, 
that can be easily further extend to build a general purpose farm control system.

## Roadmap

### M1: giri-fu-prototype

It is a proof of concept for an autonomous MCU, that is able to control 24 VAC magnetic valves in real circumstances:

- wet and dirty environment,
- wide range of temperature,
- mechanical stress.

The prototype, has been properly working since 2012.

### M2: giri-all-in-one

This is a complete solution, functionally equivalent with the giri-fu-prototype, 
but it provides a web frontend to directly control the system, check its status and change the control parameters.
     
It is using a general purpose 1-wire relay hardware adapter card, to switch the magnetic valves.

The architecture and implementation is based on microservices,
however these micro services and plugins are built into a single application that is running on a Single Board Computer.

### M3: giri-cloud

Functionally equivalent to the giri-all-in-one solution, including the same microservices and plugins, but these are packaged and deployed separately.

Some modules are running locally on a Single Board Computer, but other, central modules are running on the cloud. It is also ready for scaling the services.

### M4: giri-cloud-fu

This is functionally equivalent to the giri-cloud, but is able to connect functional units as well as general purpose adapter cards.
The newer versions of functional units are able to provide soil moisture and temperature data,
and also are able to take into consideration these values during the regulation of water flow.

The values are collected and processed centrally in order to feed back regulation parameters, in order to optimize the water consumption,
and maximize the "wellness" of the irrigated plants.

## System Components

The giri system is made of the following sub-systems listed below.
In most of the cases, each sub-system has its own repository.

| Product | M1: giri-fu-prototype | M2: giri-all-in-one | M3: giri-cloud | M4: giri-cloud-fu |
|:--------|:---------------------:|:-------------------:|:--------------:|:-----------------:|
| [giri-fu](https://github.com/tombenke/giri-fu) | [v1.0](https://github.com/tombenke/giri-fu-hw/tree/v1.0.0)  | - | - | ^v1.1 |
| [giri-fu-hw](https://github.com/tombenke/giri-fu-hw) | [v1.0](https://github.com/tombenke/giri-fu-hw) | - | - | ^v1.1 |
| [giri-all-in-one](https://github.com/tombenke/giri-all-in-one) | N.A. | v1.0 | - | - |
| [1wire-relay-hw](https://github.com/tombenke/1wire-relay-hw) | N.A. | v1.0 | v1.0 | v1.0 |
| [giri-rest-api](https://github.com/tombenke/giri-rest-api) | N.A. | v1.0 | v1.1 | v1.2 |
| [giri-rest-api-mock](https://github.com/tombenke/giri-rest-api-mock) | N.A. | v1.0 | v1.1 | v1.2 |
| [giri-web](https://github.com/tombenke/giri-web) | N.A. | v1.0 | v1.1 | v1.2 |
| [giri-system-control](https://github.com/tombenke/giri-system-control) | N.A. | v1.0 | v1.2 | v1.3 |
| [giri-cloud](https://github.com/tombenke/giri-cloud) | N.A. | N.A. | v1.0 | v1.1 |
| [giri-cloud-fu](https://github.com/tombenke/giri-cloud-fu) | N.A. | N.A | N.A. | v1.0 |

For the detailed technical specification, see the content of the corresponding version of the repository of the sub-systems.

