# giri wiki pages

## Vision

The giri system provides all the functionalities that a general purpose dripping or sprinkler irrigator system has to provide in a small farm.

It has a central control system, which makes the system autonomously work, 
and makes possible to remotely supervise and control its working via a web-based user interface,
so it is a kind of very simple [DCS](https://en.wikipedia.org/wiki/Distributed_control_system),
or [SCADA](https://en.wikipedia.org/wiki/SCADA) system.

The system implements a generic platform, 
that can be easily further extend to build a general purpose farm control system.

## Roadmap

The most important milestones of the project are listed below.


### M1: giri-fu-prototype :white_check_mark:

It is a proof of concept for an [autonomous MCU](https://github.com/tombenke/giri-fu-hw/tree/v1.0.0),
that is [running a firmware](https://github.com/tombenke/giri-fu),
which is able to control 24 VAC magnetic valves in real circumstances:

- wet and dirty environment,
- wide range of temperature,
- mechanical stress.

The [prototype](https://github.com/tombenke/giri-fu-hw/blob/v1.0.0/docs/images/prototype.jpg?raw=true), has been properly working since 2012.

### M2: giri-all-in-one :soon:

This is a complete solution, functionally equivalent with the giri-fu-prototype, 
but it provides a web frontend to directly control the system, check its status and change the control parameters.
     
It is using a general purpose [1-wire relay hardware adapter card](https://github.com/tombenke/1wire-relay-hw),
to switch the magnetic valves.

The architecture and implementation is based on microservices, using the [Seneca.js](http://senecajs.org) JavaScript micro-service framework.
On the other hand, these microservices are not deployed into a distributed environment yet.
These are built into a single application, called [__`giri-all-in-one`__](https://github.com/tombenke/giri-all-in-one) that is running on a Single Board Computer.

See the overview of relationship among the sub-projects on the
[modules dependency map](https://github.com/tombenke/giri/blob/master/docs/giri_backend_archetypes.png?raw=true).

### M3: giri-cloud _(planned)_

Functionally equivalent to the [__`giri-all-in-one`__](https://github.com/tombenke/giri-all-in-one) solution,
including the same microservices and plugins, but these are packaged and deployed separately.

Some modules are running locally on a Single Board Computer,
but other, central modules are running on the cloud. It is also ready for scaling the services.


### M4: giri-cloud-fu _(planned)_

This is functionally equivalent to the giri-cloud, but is able to connect functional units as well as general purpose adapter cards.
The newer versions of functional units are able to provide soil moisture and temperature data,
and also are able to take into consideration these values during the regulation of water flow.

The values are collected and processed centrally in order to feed back regulation parameters, in order to optimize the water consumption,
and maximize the "wellness" of the irrigated plants.


## System Components

The giri system is made of the following sub-systems listed below.
In most of the cases, each sub-system has its own repository.

It is important to note that the systems that is build on top of giri have no specific version numbers.
In combination of the several, continuously evolving sub-systems and components,
it is possible to build very different setups, in the meaning of size and complexity and functionality.

So the above mentioned milestones only defines the planned releases of these sub-systems, and components, and some hints on version dependencies.

| Product | M1: giri-fu-prototype | M2: giri-all-in-one | M3: giri-cloud | M4: giri-cloud-fu |
|:--------|:---------------------:|:-------------------:|:--------------:|:-----------------:|
| [giri-fu](https://github.com/tombenke/giri-fu/tree/v1.0.0) | [v1.0](https://github.com/tombenke/giri-fu/tree/v1.0.0) :white_check_mark: | - | - | ^v1.0 |
| [giri-fu-hw](https://github.com/tombenke/giri-fu-hw) | [v1.0](https://github.com/tombenke/giri-fu-hw/tree/v1.0.0) :white_check_mark: | - | - | ^v1.0 |
| [giri-rest-api](https://github.com/tombenke/giri-rest-api) | - | [v1.0](https://github.com/tombenke/giri-rest-api)  :white_check_mark: | ^v1.0 | ^v1.0 |
| [giri-rest-api-mock](https://github.com/tombenke/giri-rest-api-mock) | - | [v1.0](https://github.com/tombenke/giri-rest-api-mock) :white_check_mark: | ^v1.0 | ^v1.0 |
| [giri-configs](https://github.com/tombenke/giri-configs) | - | [v1.0](https://github.com/tombenke/giri-configs) :white_check_mark: | v1.1 | ^v1.2 |
| [giri-rest-api-proxy](https://github.com/tombenke/giri-rest-api-proxy) | - | [v1.0](https://github.com/tombenke/giri-rest-api-proxy) :white_check_mark: | ^v1.0 | ^v1.0 |
| [giri-web](https://github.com/tombenke/giri-web) | - | [v3.5](https://github.com/tombenke/giri-web) :white_check_mark: | ^v3.5 | ^v3.5 |
| [giri-system-control](https://github.com/tombenke/giri-system-control) | - | [v2.2](https://github.com/tombenke/giri-system-control) :white_check_mark: | ^v2.2 | ^v2.2 |
| [giri-cluster-control](https://github.com/tombenke/giri-cluster-control) | - | [v2.3](https://github.com/tombenke/giri-cluster-control) :white_check_mark: | ^v2.3 | ^v2.3 |
| [giri-sector-control](https://github.com/tombenke/giri-sector-control) | - | [v2.0](https://github.com/tombenke/giri-sector-control) :soon: | v2.2 | ^v2.3 |
| [1wire-relay-hw](https://github.com/tombenke/1wire-relay-hw) | - | [v1.0](https://github.com/tombenke/1wire-relay-hw) :soon: | v1.0 | v1.0 |
| [giri-all-in-one](https://github.com/tombenke/giri-all-in-one) | - | [v1.0](https://github.com/tombenke/giri-all-in-one) :soon: | - | - |
| [giri-cloud](https://github.com/tombenke/giri-cloud) | - | - | v1.0 | ^v1.1 |
| [giri-cloud-fu](https://github.com/tombenke/giri-cloud-fu) | - | - | - | ^v1.0 |

For the detailed technical specification, see the content of the corresponding version of the repository of the sub-systems.

