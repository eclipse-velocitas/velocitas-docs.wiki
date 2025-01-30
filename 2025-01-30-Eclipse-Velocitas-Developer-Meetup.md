# Eclipse Velocitas Developer Meetup

**Date:** 2025-01-30

**Time:** 13:00 CET

**Link: https://eclipse.zoom.us/j/87644929505?pwd=cTRpYklVaS9xYjlhMXRtbS9IN0FCQT09**

## Agenda / Meeting Minutes
1. General: Introduction to the meeting, agenda ..., 5 mins
1. General: Are there other agenda points?, 2 mins
1. What's new?
   * Improve communication performance by using IDs instead of full path names
      * comparison of long strings could take long computing times
      * application code is still using strings, application has not to care about that
   * Git location of custom repos for MQTT certificates? Should be possible, should be included in the SDK installer via the requirements file. Please modify the SDK installer file. -> please write an issue
1. What's up?
   * Databroker API kuksa.val.v2 is only supported by C++ since SDK v0.6.0, but it is disabled by default. To enable it in Velocitas apps please set env variable in context of app: export KUKSA_DATABROKER_API=kuksa.val.v2
1. Upcoming events:
   * [SDV Community Day, March 25th - 26th, Rotterdam @Lunatech](https://www.eclipse-foundation.events/event/SDVCommunityDays/home)