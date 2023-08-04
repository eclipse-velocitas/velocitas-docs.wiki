# Eclipse Velocitas Developer Meetup

**Date:** 2023/03/08

**Time:** 13:00 CET

**Link: https://eclipse.zoom.us/j/87246137907?pwd=RmREVUVPYytMV255dXJpZXAxY0FxUT09**

## Attendees
* Swetha (BGSW)
* Mladen Milutinovic (eTAS)
* Holger (eTAS) 
* Lincoln Bacchus (42WOB)
* Björn (eTAS)
* Dennis (eTAS)
* Abir (42WOB)
* Ebrahim (eTAS)
* Dominic (eTAS)
* Sebastian (eTAS)
* Marko Gloginja (eTAS)
* Eike (42WOB)
* Arvind (BGSW)
* Komal Yerra (eTAS)
* Mathias Danzeisen (eTAS)
* John
* Madhusree
* Andy (BEG)

## Agenda / Meeting Minutes
1. General: Introduction of new participants, 10 mins
1. General: Are there other agenda points?, 2 mins
1. What's new?
   * Velocitas App Manifest changes. Background information. What's the problem we are solving.
     * The AppManifest is the only source of truth in the vehicle app template for:
     * Local development environments and configs
     * deployment specs generation
     * Velocitas CI/CD workflow
     * OCI Image creation
   * Velocitas AppManifest will be published step-by-step during implementation
   * Velocitas planning will be also done in public in the future
   * Model life cycle management - now available. (Demo on request.)
     * see here: https://github.com/eclipse-velocitas/vehicle-app-python-template/blob/main/app/AppManifest.json
       * -> "src": "https://github.com/COVESA/vehicle_signal_specification/releases/download/v3.0/vss_rel_3.0.json"
1. Replacement of Docker-Desktop on Mac (on request).
   * Alternative solution is requested from other companies -> colima works for MacOS , podman (RedHat) for Windows environment, https://rancherdesktop.io/ could be a further alternative, uses colima and works on MacOS and also on the other OS
     * If requested, a demo could be done in the next developers meetup
1. Deeper discussion about architecture ideas.
   * Request on more information on Velocitas architecture or some issues, please raise and let us know
   * If you want to know more about e.g. Life Cycle Management, raise the question, so that the topic can be prepared for the next meeting
1. Raise your question here on Gitter: https://app.gitter.im/#/room/#eclipse-velocitas_support:gitter.im
1. Q&A: Feature Requests / Feedback / Bug Reports, 30 mins
