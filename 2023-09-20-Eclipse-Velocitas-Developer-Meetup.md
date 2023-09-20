# Eclipse Velocitas Developer Meetup

**Date:** 2023-09-20

**Time:** 13:00 CEST

**Link: https://eclipse.zoom.us/j/87246137907?pwd=RmREVUVPYytMV255dXJpZXAxY0FxUT09**

## Attendees
* Bjoern (Product Owner Velocitas ETAS)
* Aric (E2E Team ETAS Shanghai)
* Dennis (ETAS - Velocitas Developer - mainly CLI, but not limited to CLI ;-) )
* Dominic (ETAS - Velocitas Developer - focussing on architecture)
* Markus (ETAS - Velocitas Developer - supports in every Velocitas area)
* Mladen (ETAS - located in Belgrad - Velocitas Developer - supports in every Velocitas area)
* Motohiro Shibakawa (Denso Germany in Munich - digging into SDV development environment) 
* Andy - (Bosch Engineering GmbH - doing a bit of marketing and community management)
* Marko - (ETAS - located in Belgrad - Velocitas Developer - supports in every Velocitas area)
* Mark Hu (Aptiv)

## Agenda / Meeting Minutes
1. General: Introduction to the meeting, agenda ..., 5 mins
1. General: Are there other agenda points?, 2 mins
   * ...
1. What's new?
   * ~~Velocitas create command (demo), 10 mins~~ - sorry, not yet finished
      * shifted to next meeting
   * Re-Integration of gRPC service usage, 10 mins
      * direct service invocation in the past - before VSS, now VSS - KUKSA databroker is used
      * VSC will be used in the future, and will be implemented in Velocitas
      * AppManifest changed a bit for gRPC service support, gRPC interface is also supported
      * adding services is now easier
      * rolled out on the main line
1. What's up?
   * on the way to finish the create command -> create Velocitas project, language selection will be done during creation
   * Improvement of test coverage ongoing
1. Upcoming autumn events (again):
   * Join the [ETAS Developer Summit 2023 | **September 28**](https://www.etas.com/en/company/etas-developer-summit-2023-on-september-28.php)
   * Join SDV at [EclipseCon 2023 in Ludwigsburg, Germany | **October 16-19**](https://www.eclipsecon.org/2023):
     * ["Building your own vehicle application with Eclipse SDV"](https://www.eclipsecon.org/2023/sessions/building-your-own-vehicle-application-eclipse-sdv) by Sven Jeroschewski
     * ["Driving the automotive industry into the future with Open Source [...]"](https://www.eclipsecon.org/2023/sessions/driving-automotive-industry-future-open-source-eclipse-automotive-open-collaboration) by Andy Riexinger
     * ["Managing your vehicle software with Eclipse Kanto and Eclipse Leda"](https://www.eclipsecon.org/2023/sessions/managing-your-vehicle-software-eclipse-kanto-and-eclipse-leda) by Kristiyan Gostev and Vasil Ivanov
   * Join the [Eclipse SDV Hackathon Challenge at Accenture Munich | **November 28-30**](https://www.eventbrite.com/e/eclipse-sdv-hackathon-challenge-tickets-679248198647?aff=oddtdtcreator)
1. Q&A: Feature Requests / Feedback / Bug Reports
   * Question/issues about pre-commit actions:
      * [VSC](https://github.com/COVESA/vehicle_service_catalog) -> vehicle service catalogue, COVESA foundation, a standardization group
      * [VSS](https://github.com/COVESA/vehicle_signal_specification) -> vehicle signal specification, also a COVESA foundation, but a separate project
