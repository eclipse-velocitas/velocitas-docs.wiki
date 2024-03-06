# Eclipse Velocitas Developer Meetup

**Date:** 2024-03-06

**Time:** 13:00 CET

**Link: https://eclipse.zoom.us/j/87246137907?pwd=RmREVUVPYytMV255dXJpZXAxY0FxUT09**

## Attendees
* Markus
* Dennis
* Manju Kiran
* Motohiro Shibakawa (Denso)
* Lukas
* Badii Enn
* Andy

## Agenda / Meeting Minutes
1. General: Introduction to the meeting, agenda ..., 5 mins
1. General: Are there other agenda points?, 2 mins
1. What's new?
1. What's up?
   * fixed issue with Paho MQTT from last call (see [PR](https://github.com/eclipse-velocitas/vehicle-app-python-sdk/pull/119))
      * possibility to change the root for the SDK is soon available (in review), but hard to test
   * uProtocol integration / Core & Extension CLI support
      * https://github.com/eclipse-velocitas/pkg-velocitas-uprotocol/blob/main/README.md
      * https://github.com/eclipse-velocitas/pkg-velocitas-main
         * now it is possible to use single components from packages
      * final steps for CLI adaptions to support new core and extension concept -> we can show something next time
   * Currently working on C++ 
      * implemented authentication for MQTT clients (see [PR](https://github.com/eclipse-velocitas/vehicle-app-cpp-sdk/pull/77))
      * working on arm build (cross compilation)
1. Upcoming events:
   * [SDV Community Day, March 19th - 20th, at AVL in Graz](https://gitlab.eclipse.org/eclipse-wg/sdv-wg/sdv-community-days/2024-q1-communitydays-avl/-/blob/main/agenda.md)
   * [Open Code Experience, October 22nd - 24th in Mainz](https://www.opencode-x.org/event/778b82cc-6834-48a4-a58e-f883c5a7b8c9/summary) with 
      * [own Automotive Track -> Open Code for Automotive, same time, same location](https://www.opencode-x.org/event/778b82cc-6834-48a4-a58e-f883c5a7b8c9/websitePage:d99cc86b-2392-44fe-a893-2902195e5f2f)
