# Eclipse Velocitas Developer Meetup

**Date:** 2023-09-06

**Time:** 13:00 CEST

**Link: https://eclipse.zoom.us/j/87246137907?pwd=RmREVUVPYytMV255dXJpZXAxY0FxUT09**

## Attendees
Sven Jeroschewski, Sanya Tripathi, Mladen Milutinovic, Mike Haller, Marko Gloginja, Johannes Kristan, Markus Petke, Bjoern Hornburg

## Agenda / Meeting Minutes
1. General: Introduction to the meeting, agenda ..., 5 mins
1. General: Are there other agenda points?, 2 mins
   * 
1. What's new?
   * AppManifest version 3 released in C++ and Python SDKs + templates
   * Concept for Velocitas CLI create command finished
1. What's up?
   * Improving test automation ongoing
1. Upcoming autumn events:
   * Join the [ETAS Developer Summit 2023 | **September 28**](https://www.etas.com/en/company/etas-developer-summit-2023-on-september-28.php)
   * Join SDV at [EclipseCon 2023 in Ludwigsburg, Germany | **October 16-19**](https://www.eclipsecon.org/2023):
     * ["Building your own vehicle application with Eclipse SDV"](https://www.eclipsecon.org/2023/sessions/building-your-own-vehicle-application-eclipse-sdv) by Sven Jeroschewski
     * ["Driving the automotive industry into the future with Open Source [...]"](https://www.eclipsecon.org/2023/sessions/driving-automotive-industry-future-open-source-eclipse-automotive-open-collaboration) by Andy Riexinger
     * ["Managing your vehicle software with Eclipse Kanto and Eclipse Leda"](https://www.eclipsecon.org/2023/sessions/managing-your-vehicle-software-eclipse-kanto-and-eclipse-leda) by Kristiyan Gostev and Vasil Ivanov
   * Join the [Eclipse SDV Hackathon Challenge at Accenture Munich | **November 28-30**](https://www.eventbrite.com/e/eclipse-sdv-hackathon-challenge-tickets-679248198647?aff=oddtdtcreator)
1. Q&A: Feature Requests / Feedback / Bug Reports
   * Question/issues about pre-commit actions:
     * Pre-commit action always re-adds license header to user modified files (in user projects instantiated from one of our templates):
       * If it contains still our Velocitas license, then it would re-add the wrong license.
       * If it is already changed by user to their own license, this might lead to replacement in one of the Velocitas maintained files, where the original header should stay.
     * black linter reformats code in a way, flake8 linter doesn't like