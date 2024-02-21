# Eclipse Velocitas Developer Meetup

**Date:** 2024-02-21

**Time:** 13:00 CET

**Link: https://eclipse.zoom.us/j/87246137907?pwd=RmREVUVPYytMV255dXJpZXAxY0FxUT09**

## Attendees
* Bjoern
* Dennis
* Lukas
* Markus
* Manju Kiran
* Dominic
* Sadhana Konge
* Aishwarya
* Ihor
* Andy

## Agenda / Meeting Minutes
1. General: Introduction to the meeting, agenda ..., 5 mins
1. General: Are there other agenda points?, 2 mins
1. What's new?
1. What's up?
   * Explain designated repo structure for uProtocol integration
      * markdown file for the concept in the repo with some scripts and explanation
      * [link to the repo](https://github.com/eclipse-velocitas/pkg-velocitas-uprotocol)
      * [link to the PR](https://github.com/eclipse-velocitas/pkg-velocitas-uprotocol/pull/1)
      * Java support as uProtocol mainly written in Java, later on there will be C++ and Rust support
      * provision of tooling and glue code
      * initial workflows are provided
      * uService catalogue is also supported
      * tool manager for uProtocol tools to e.g., download them
      * Please have a look on the PR and give some suggestions
   * model generator PR for VSS support
      * some unit tests are failing
      * [link to the PR](https://github.com/eclipse-velocitas/vehicle-model-generator/pull/51)
1. Upcoming events:
   * [BCX24, February 26th - 28th](https://bosch-connected-world.com/hackathon/)
   * [SDV Community Day, March 19th - 20th, at AVL in Graz](https://gitlab.eclipse.org/eclipse-wg/sdv-wg/sdv-community-days/2024-q1-communitydays-avl/-/blob/main/agenda.md)
1. Q&A: Feature Requests / Feedback / Bug Reports
   * Manju (Valeo) started with digital.auto and Velocitas and using the workflow to deploy on a Raspi -> going smooth
      * <v2.0 it works fine, >2.0 there are some failures
      * [a solution will be provided via PR](https://github.com/eclipse-velocitas/vehicle-app-python-template/issues/225)
      * issue on the python side
