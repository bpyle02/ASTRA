# SWENG 894 - Software Testing Report (STR)
**Project Name** — ASTRA</br>
**Group 12** — Brandon Pyle & Chris Allen</br>
**Date** — 12/11/26
## 1. Introduction & Testing Overview
### 1.1 Purpose
The purpose of the Software Testing Report is to document everything that went into the testing of this project from methodology to implementation and code coverage. This document contains 6 main sections: the introduction and testing overview, test case specifications, test implementation and execution, test results and quality analysis, the requirements traceability matrix, and the conclusion. Throughout the course of this project, our team performed unit/component testing, system/integration testing, and user acceptance testing. In this document, we will document these tests, the processes we used, and the results.
### 1.2 Testing Methodology & Strategy
For this project, we chose an agile/sprint-based testing methodology. Many people in the industry prefer test-driven-design, which creates tests before coding begins, but, for our purposes, we found the more traditional method of coding first and testing later to work best. Although we got started with our testing a little bit late in the project, once we got started, we had a good cadence of completing the code for each sprint, writing tests, and submitting our weekly progress report.
### 1.3 Testing Tools, Frameworks, and Suites
In this report, we have split up the test cases into three main groups: unit tests, system / integration tests, and user acceptance tests. However, we have also included a couple subtypes. To simplify things, we have included component tests in the unit tests group and API tests in the system / integration tests group. Additionally, it is important to note that we did not do any manual user acceptance testing or user experience testing due to time constraints. Instead, we created some automated tests to make sure our expectations for the application flow, user experience, and user interface were met.
| Test Type | Tools / Frameworks | Environment / Configuration | Execution Method |
| :--- | :--- | :--- | :--- |
| **Unit Testing (including component tests)** | JUnit 5, Spring Boot Test, Mockito, AssertJ | Java, Maven | Automated |
| **System / Integration Testing (including API tests)** | JUnit 5, Spring Boot Test, Mockito, AssertJ | Java, Maven | Automated |
| **User Acceptance Testing (UAT)** | Vitest, React Testing Library | Node, Vite; mocked backend | Automated |
## 2. Test Case Specifications
In total, we wrote 172 tests for this project. This includes 93 backend JUnit tests and 79 frontend Vitest tests. Each section below represents the tests for one the 3 test types (unit, system / integration, or UAT). In each section is a table with a row for each test case, the associated user story, the test case name, the expected result, and the status.
### 2.1 Unit / Component Test Specifications
The unit and component tests are all backend tests dealing mostly with things like data integrity and application logic. There are 85 total tests in this section.
| Test ID | Story ID | Test Case Name | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| `TC-001` | `US-04` | `temperatureCommandReturnsUpdatedSatellite` | Temperature command returns updated satellite. | PASSED |
| `TC-002` | `US-04` | `missingSatelliteReturns404` | Missing satellite returns 404. | PASSED |
| `TC-003` | `US-04` | `divertPowerRequiresContactAndReturnsUpdatedSatellite` | Divert power requires contact and returns updated satellite. | PASSED |
| `TC-004` | `US-04` | `missingOrMalformedTemperatureReturns400WithoutCallingService` | Missing or malformed temperature returns 400 without calling service. | PASSED |
| `TC-005` | `US-06` | `batteryLevelOutsideCreationRangeReturnsBadRequestBeforeSaving` | Battery level outside creation range returns bad request before saving. | PASSED |
| `TC-006` | `US-06` | `creationPersistsBatteryLevelIncludingRangeBoundaries` | Creation persists battery level including range boundaries. | PASSED |
| `TC-007` | `US-04` | `successfulSatelliteCreationReturns201` | Successful satellite creation returns 201. | PASSED |
| `TC-008` | `US-03` | `customOrbitValidationReturnsMissingParametersInResponse` | Custom orbit validation returns missing parameters in response. | PASSED |
| `TC-009` | `US-03` | `predefinedOrbitTypesRejectAllCustomOrbitParameters` | Predefined orbit types reject all custom orbit parameters. | PASSED |
| `TC-010` | `US-03` | `customAltitudeBelowEarthRadiusReturnsBadRequest` | Custom altitude below earth radius returns bad request. | PASSED |
| `TC-011` | `US-03` | `invalidCustomOrbitParametersReturnRangesInBadRequestMessage` | Invalid custom orbit parameters return ranges in bad request message. | PASSED |
| `TC-014` | `US-08` | `freePlayGroundStationsExcludeScenarioSeededStations` | Free play ground stations exclude scenario seeded stations. | PASSED |
| `TC-015` | `US-08` | `scenarioGroundStationsIncludeScenarioSeededStations` | Scenario ground stations include scenario seeded stations. | PASSED |
| `TC-016` | `US-08` | `creatingGroundStationRequestsPredictionRefresh` | Creating ground station requests prediction refresh. | PASSED |
| `TC-017` | `US-08` | `creatingGroundStationWithExistingNameIsRejected` | Creating ground station with existing name is rejected. | PASSED |
| `TC-018` | `US-08` | `freePlayCanReuseNameUsedByScenarioSeededStation` | Free play can reuse name used by scenario seeded station. | PASSED |
| `TC-019` | `US-08` | `sameFreePlaySessionCannotCreateDuplicateGroundStationName` | Same free play session cannot create duplicate ground station name. | PASSED |
| `TC-020` | `US-08` | `creatingGroundStationWithoutNameIsRejected` | Creating ground station without name is rejected. | PASSED |
| `TC-021` | `US-08` | `renamingGroundStationToAnotherStationsNameIsRejectedButKeepingItsOwnNameIsAllowed` | Renaming ground station to another stations name is rejected but keeping its own name is allowed. | PASSED |
| `TC-022` | `US-08` | `deletingGroundStationRemovesContactWindowsBeforeStationAndRequestsRefresh` | Deleting ground station removes contact windows before station and requests refresh. | PASSED |
| `TC-023` | `US-08` | `groundStationUsedAsLaunchSiteCannotBeDeleted` | Ground station used as launch site cannot be deleted. | PASSED |
| `TC-024` | `US-08` | `missingGroundStationDoesNotDeleteOrRequestRefresh` | Missing ground station does not delete or request refresh. | PASSED |
| `TC-025` | `US-08` | `updateDoesNotTriggerPredictionRefresh` | Update does not trigger prediction refresh. | PASSED |
| `TC-026` | `US-03` | `inclinedOrbitStartsAboveLaunchSiteHeadingNorth` | Inclined orbit starts above launch site heading north. | PASSED |
| `TC-027` | `US-03` | `ellipticalAndRetrogradeOrbitsStartAboveLaunchSite` | Elliptical and retrograde orbits start above launch site. | PASSED |
| `TC-028` | `US-03` | `standardOrbitTooShallowForLaunchLatitudeIsRaisedToIt` | Standard orbit too shallow for launch latitude is raised to it. | PASSED |
| `TC-029` | `US-03` | `customInclinationThatCannotReachLaunchSiteIsRejected` | Custom inclination that cannot reach launch site is rejected. | PASSED |
| `TC-030` | `US-03` | `satelliteClimbsFromLaunchSiteThenEntersOrbitAboveIt` | Satellite climbs from launch site then enters orbit above it. | PASSED |
| `TC-031` | `US-03` | `equatorialLaunchFromKennedyCrossesAtlanticDropZoneWhileAboveKennedysHorizon` | Equatorial launch from kennedy crosses atlantic drop zone while above kennedys horizon. | PASSED |
| `TC-032` | `US-03` | `equatorialLaunchFromJohnsonCrossesSolarCheckpointThenPayloadZoneWithinTimeLimit` | Equatorial launch from johnson crosses solar checkpoint then payload zone within time limit. | PASSED |
| `TC-033` | `US-06` | `activePowerSourceDepletesAndAutomaticallyFallsBackAtZero` | Active power source depletes and automatically falls back at zero. | PASSED |
| `TC-034` | `US-04` | `deployedPanelsChangeTheForceDrivenTrajectory` | Deployed panels change the force driven trajectory. | PASSED |
| `TC-035` | `US-04` | `releasingPayloadReducesMassAppliesRecoilAndPersistsTheNewOrbit` | Releasing payload reduces mass applies recoil and persists the new orbit. | PASSED |
| `TC-036` | `US-03` | `highlyEllipticalOrbitPathUsesUniformTrueAnomalySamples` | Highly elliptical orbit path uses uniform true anomaly samples. | PASSED |
| `TC-037` | `US-03` | `initializationRejectsEllipticalOrbitThatIntersectsEarth` | Initialization rejects elliptical orbit that intersects earth. | PASSED |
| `TC-038` | `US-03` | `orbitPathRefreshesFromTheCurrentSimulationDate` | Orbit path refreshes from the current simulation date. | PASSED |
| `TC-039` | `US-04` | `commandsPersistRequestedValuesAndPreserveIdentity` | Commands persist requested values and preserve identity. | PASSED |
| `TC-040` | `US-04` | `panelsCanBeDeployedAndRetracted` | Panels can be deployed and retracted. | PASSED |
| `TC-041` | `US-04` | `powerCommandTogglesBetweenBatteryAndFuelAndSkipsAnEmptySource` | Power command toggles between battery and fuel and skips an empty source. | PASSED |
| `TC-042` | `US-04` | `depletedBatteryAutomaticallySelectsFuel` | Depleted battery automatically selects fuel. | PASSED |
| `TC-043` | `US-04` | `alreadyReleasedPayloadIsNotSeparatedTwice` | Already released payload is not separated twice. | PASSED |
| `TC-044` | `US-04` | `missingSatelliteDoesNotWriteAnything` | Missing satellite does not write anything. | PASSED |
| `TC-045` | `US-03` | `creationInitializesOrbitAfterSavingAndReturnsTemperature` | Creation initializes orbit after saving and returns temperature. | PASSED |
| `TC-046` | `US-03` | `creationUsesStandardAltitudeAndPathParameters` | Creation uses standard altitude and path parameters. | PASSED |
| `TC-047` | `US-18` | `freePlayCannotUseScenarioSeededLaunchSites` | Free play cannot use scenario seeded launch sites. | PASSED |
| `TC-048` | `US-03` | `creationRequiresCustomElementsAndRejectsStandardOverrides` | Creation requires custom elements and rejects standard overrides. | PASSED |
| `TC-049` | `US-03` | `missingCustomParametersNameOnlyTheirSelectedOrbitCategory` | Missing custom parameters name only their selected orbit category. | PASSED |
| `TC-050` | `US-03` | `creationAcceptsCustomAltitudeAndPathElements` | Creation accepts custom altitude and path elements. | PASSED |
| `TC-051` | `US-08` | `creationRequiresAnExistingLaunchSite` | Creation requires an existing launch site. | PASSED |
| `TC-052` | `US-08` | `launchSiteIsMatchedByNameIgnoringCaseAndSurroundingSpaces` | Launch site is matched by name ignoring case and surrounding spaces. | PASSED |
| `TC-053` | `US-08` | `ambiguousLaunchSiteNameIsRejected` | Ambiguous launch site name is rejected. | PASSED |
| `TC-054` | `US-08` | `creationRejectsRaanAndMeanAnomalyBecauseTheLaunchSiteSetsThem` | Creation rejects raan and mean anomaly because the launch site sets them. | PASSED |
| `TC-055` | `US-08` | `unreachableLaunchSiteReturnsBadRequestBeforeSaving` | Unreachable launch site returns bad request before saving. | PASSED |
| `TC-056` | `US-18` | `creationWithScenarioStartsMissionAfterSaving` | Creation with scenario starts mission after saving. | PASSED |
| `TC-057` | `US-18` | `scenarioRejectsSatelliteLaunchedFromTheWrongSite` | Scenario rejects satellite launched from the wrong site. | PASSED |
| `TC-058` | `US-03` | `creationRejectsStandardHighlyEllipticalOrbitThatIntersectsEarth` | Creation rejects standard highly elliptical orbit that intersects earth. | PASSED |
| `TC-059` | `US-03` | `creationRejectsInvalidCustomOrbitalElements` | Creation rejects invalid custom orbital elements. | PASSED |
| `TC-060` | `US-04` | `updatePreservesSimulationAndDeploymentState` | Update preserves simulation and deployment state. | PASSED |
| `TC-061` | `US-04` | `missingUpdateAndDeleteDoNotWrite` | Missing update and delete do not write. | PASSED |
| `TC-062` | `US-04` | `existingSatelliteCanBeDeleted` | Existing satellite can be deleted. | PASSED |
| `TC-063` | `US-18` | `validScenarioIsSavedWithItsLaunchSiteObjectivesAndEvents` | Valid scenario is saved with its launch site objectives and events. | PASSED |
| `TC-064` | `US-18` | `invalidScenarioReportsEveryProblemWithItsPath` | Invalid scenario reports every problem with its path. | PASSED |
| `TC-065` | `US-18` | `ambiguousLaunchSiteNameIsRejected` | Ambiguous launch site name is rejected. | PASSED |
| `TC-066` | `US-18` | `scenarioInUseCannotBeDeleted` | Scenario in use cannot be deleted. | PASSED |
| `TC-067` | `US-25` | `statusAndCommandsUseSimulatedTimeInsteadOfWallClock` | Status and commands use simulated time instead of wall clock. | PASSED |
| `TC-068` | `US-05` | `failedSatelliteDoesNotPreventOthersFromUpdatingAndPublishing` | Failed satellite does not prevent others from updating and publishing. | PASSED |
| `TC-069` | `US-31` | `changingSpeedAdvancesWholeFleetAndCanReturnToNormal` | Changing speed advances whole fleet and can return to normal. | PASSED |
| `TC-070` | `US-05` | `emptyFleetDoesNotPublishTelemetry` | Empty fleet does not publish telemetry. | PASSED |
| `TC-071` | `US-25` | `dailyPredictionsContinueAfterInvalidSatelliteAndCoverAllStations` | Daily predictions continue after invalid satellite and cover all stations. | PASSED |
| `TC-072` | `US-25` | `dailyPredictionsCleanPastWindowsWithoutPublishingTelemetry` | Daily predictions clean past windows without publishing telemetry. | PASSED |
| `TC-073` | `US-25` | `predictionsStartFromSatellitesCurrentSimulatedOrbit` | Predictions start from satellites current simulated orbit. | PASSED |
| `TC-074` | `US-10` | `broadcastsImmutableFullSatelliteStateToAllClients` | Broadcasts immutable full satellite state to all clients. | PASSED |
| `TC-075` | `US-10` | `failedAndClosedClientsDoNotReceiveSubsequentFrames` | Failed and closed clients do not receive subsequent frames. | PASSED |
| `TC-077` | `US-18` | `eventFiresOnceWhenItsTriggerIsMet` | Event fires once when its trigger is met. | PASSED |
| `TC-078` | `US-18` | `regionTriggerFiresWhenSatelliteEntersRegion` | Region trigger fires when satellite enters region. | PASSED |
| `TC-079` | `US-18` | `deployingPayloadInsideTargetCompletesMission` | Deploying payload inside target completes mission. | PASSED |
| `TC-080` | `US-18` | `deployingPayloadOutsideTargetOrAltitudeFailsMission` | Deploying payload outside target or altitude fails mission. | PASSED |
| `TC-081` | `US-18` | `oneDeploymentCompletesOnlyTheObjectiveItMatches` | One deployment completes only the objective it matches. | PASSED |
| `TC-082` | `US-18` | `finishedMissionsAndSatellitesWithoutMissionsAreIgnored` | Finished missions and satellites without missions are ignored. | PASSED |
| `TC-083` | `US-18` | `deployingSolarPanelsInsideCheckpointCompletesTheObjective` | Deploying solar panels inside checkpoint completes the objective. | PASSED |
| `TC-084` | `US-18` | `togglingSolarPanelsOutsideCheckpointOrIntoWrongStateFailsTheObjective` | Toggling solar panels outside checkpoint or into wrong state fails the objective. | PASSED |
| `TC-085` | `US-18` | `orderedObjectivesCompleteOneAfterAnother` | Ordered objectives complete one after another. | PASSED |
| `TC-086` | `US-18` | `deployingPayloadBeforeTheEarlierObjectiveFailsTheMission` | Deploying payload before the earlier objective fails the mission. | PASSED |
| `TC-087` | `US-07` | `SatelliteTemperatureCalculatorTest` | All thermal checks pass for the satellite temperature calculator. | PASSED |
| `TC-088` | `US-25` | `passAlreadyInProgressWhenPredictionStartsIsRecorded` | Pass already in progress when prediction starts is recorded. | PASSED |
### 2.2 System / Integration and API Test Specifications
Below are the system / integration and API tests. There are 8 total tests in this section.
| Test ID | Story ID | Test Case Name | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| `TC-012` | `US-31` | `speedCommandValidatesAndReadsBackSharedState` | Speed command validates and reads back shared state. | PASSED |
| `TC-013` | `US-01` | `contextLoads` | Context loads. | PASSED |
| `TC-076` | `US-07` | `propagatedTemperatureIsSavedAndReturnedBySatelliteEndpoints` | Propagated temperature is saved and returned by satellite endpoints. | PASSED |
| `TC-161` | `US-38` | `endingAGuestSessionDeletesItsDataAndReturnsTheDebrief` | Ending a guest session returns its debrief and removes its session data. | PASSED |
| `TC-162` | `US-38` | `switchingModeAsAGuestDiscardsThePreviousSession` | Switching a guest from free play to scenario mode discards the previous session. | PASSED |
| `TC-163` | `US-37` | `registeredUsersKeepTheirSessionsAndLeaderboardEntries` | Ending a registered user's session preserves the completed session and leaderboard entry. | PASSED |
| `TC-164` | `US-38` | `deletingAGuestRemovesTheAccountAndAnOngoingSession` | Deleting a guest removes the guest account and ongoing session data. | PASSED |
| `TC-165` | `US-38` | `guestUsernamesCannotBeRegistered` | Guest-prefixed usernames cannot be registered as regular accounts. | PASSED |
### 2.3 User Acceptance Testing (UAT) Status and Automated Acceptance-Style UI Checks
While we did not do any manual testing with real end users, we did create many frontend tests to make sure the frontend navigation works, UI elements display correctly, API calls update the frontend as expected, etc. There are 79 total tests in this section.
| Test ID | Story ID | Test Case Name | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| `TC-089` | `US-34` | Clicking the back button from the /create-satellite screen opens the settings menu | Clicking the back button from the /create-satellite screen opens the settings menu. | PASSED |
| `TC-090` | `US-34` | Clicking the back button from the /delete-satellite screen opens the settings menu | Clicking the back button from the /delete-satellite screen opens the settings menu. | PASSED |
| `TC-091` | `US-35` | Clicking the back button from the /create-ground-station screen opens the settings menu | Clicking the back button from the /create-ground-station screen opens the settings menu. | PASSED |
| `TC-092` | `US-35` | Clicking the back button from the /delete-ground-station screen opens the settings menu | Clicking the back button from the /delete-ground-station screen opens the settings menu. | PASSED |
| `TC-093` | `US-34` | Submitting an invalid satellite name sends a backend error and no database mutation | Submitting an invalid satellite name sends a backend error and no database mutation. | PASSED |
| `TC-094` | `US-34` | Submitting an invalid satellite mass sends a backend error and no database mutation | Submitting an invalid satellite mass sends a backend error and no database mutation. | PASSED |
| `TC-095` | `US-34` | Submitting an invalid satellite batteryLevel sends a backend error and no database mutation | Submitting an invalid satellite batteryLevel sends a backend error and no database mutation. | PASSED |
| `TC-096` | `US-34` | Submitting an invalid satellite launchSite sends a backend error and no database mutation | Submitting an invalid satellite launchSite sends a backend error and no database mutation. | PASSED |
| `TC-097` | `US-34` | Submitting an invalid satellite orbitAltitudeType sends a backend error and no database mutation | Submitting an invalid satellite orbitAltitudeType sends a backend error and no database mutation. | PASSED |
| `TC-098` | `US-34` | Submitting an invalid satellite orbitPathType sends a backend error and no database mutation | Submitting an invalid satellite orbitPathType sends a backend error and no database mutation. | PASSED |
| `TC-099` | `US-34` | Submitting an invalid satellite custom orbit semiMajorAxis sends a backend error | Submitting an invalid satellite custom orbit semiMajorAxis sends a backend error. | PASSED |
| `TC-100` | `US-34` | Submitting an invalid satellite custom orbit eccentricity sends a backend error | Submitting an invalid satellite custom orbit eccentricity sends a backend error. | PASSED |
| `TC-101` | `US-34` | Submitting an invalid satellite custom orbit inclination sends a backend error | Submitting an invalid satellite custom orbit inclination sends a backend error. | PASSED |
| `TC-102` | `US-34` | Submitting an invalid satellite custom orbit argumentOfPerigee sends a backend error | Submitting an invalid satellite custom orbit argumentOfPerigee sends a backend error. | PASSED |
| `TC-103` | `US-34` | Submitting an invalid satellite custom orbit raan sends a backend error | Submitting an invalid satellite custom orbit raan sends a backend error. | PASSED |
| `TC-104` | `US-34` | Submitting an invalid satellite custom orbit meanAnomaly sends a backend error | Submitting an invalid satellite custom orbit meanAnomaly sends a backend error. | PASSED |
| `TC-105` | `US-35` | Submitting an invalid ground station name sends a backend error and no database mutation | Submitting an invalid ground station name sends a backend error and no database mutation. | PASSED |
| `TC-106` | `US-35` | Submitting an invalid ground station latitude sends a backend error and no database mutation | Submitting an invalid ground station latitude sends a backend error and no database mutation. | PASSED |
| `TC-107` | `US-35` | Submitting an invalid ground station longitude sends a backend error and no database mutation | Submitting an invalid ground station longitude sends a backend error and no database mutation. | PASSED |
| `TC-108` | `US-35` | Submitting an invalid ground station altitude sends a backend error and no database mutation | Submitting an invalid ground station altitude sends a backend error and no database mutation. | PASSED |
| `TC-109` | `US-28` | Clicking the back button from ?fromDebrief=session%20one returns to the correct page | Clicking the back button from the mission debrief screen redirects to the correct page. | PASSED |
| `TC-110` | `US-28` | Clicking the back button from returns to the correct page | Clicking the back button from returns to the correct page. | PASSED |
| `TC-111` | `US-30` | Clicking FREE PLAY creates the matching session and navigates to its destination | Clicking FREE PLAY creates the matching session and navigates to its destination. | PASSED |
| `TC-112` | `US-30` | Clicking SCENARIOS creates the matching session and navigates to its destination | Clicking SCENARIOS creates the matching session and navigates to its destination. | PASSED |
| `TC-113` | `US-34` | Creating a satellite adds it to the database and displays it on the Mission Control screen | Creating a satellite adds it to the database and displays it on the Mission Control screen. | PASSED |
| `TC-114` | `US-34` | Deleting a satellite removes it from the database and displays it on the Mission Control screen | Deleting a satellite removes it from the database and displays it on the Mission Control screen. | PASSED |
| `TC-115` | `US-35` | Creating a ground station adds it to the database and displays it on the Mission Control screen | Creating a ground station adds it to the database and displays it on the Mission Control screen. | PASSED |
| `TC-116` | `US-35` | Deleting a ground station removes it from the database and the Mission Control screen | Deleting a ground station removes it from the database and the Mission Control screen. | PASSED |
| `TC-117` | `US-27` | Successfully logging in opens the mode selection menu even if the server returns an active session | Successfully logging in opens the mode selection menu even if the server returns an active session. | PASSED |
| `TC-118` | `US-27` | An expired session token opens the login page | An expired session token opens the login page. | PASSED |
| `TC-119` | `US-27` | A saved token keeps the user logged in when the server can't be reached | A saved token keeps the user logged in when the server can't be reached. | PASSED |
| `TC-120` | `US-27` | Navigating to the root path while logged in displays the Mission Control screen | Navigating to the root path while logged in displays the Mission Control screen. | PASSED |
| `TC-121` | `US-27` | Logging out from the mode selection clears the token and opens the login page | Logging out from the mode selection clears the token and opens the login page. | PASSED |
| `TC-122` | `US-28` | Stats for the selected Scenario are displayed and sorted properly | Stats for the selected Scenario are displayed and sorted properly. | PASSED |
| `TC-123` | `US-28` | Cicking on a scenario tab loads its leaderboard | Clicking on a scenario tab loads its leaderboard. | PASSED |
| `TC-124` | `US-28` | Displays a message if no one has flown the selected scenario | Displays a message if no one has flown the selected scenario. | PASSED |
| `TC-125` | `US-28` | Displays an error message when scenario loading fails | Displays an error message when scenario loading fails. | PASSED |
| `TC-126` | `US-28` | Displays an error message when leaderboard loading fails | Displays an error message when leaderboard loading fails. | PASSED |
| `TC-127` | `US-31` | Changing the simulation speed changes the simulation speed in the backend | Changing the simulation speed changes the simulation speed in the backend. | PASSED |
| `TC-128` | `US-31` | When changing the simulation speed fails, an error message is displayed and the current speed is preserved | When changing the simulation speed fails, an error message is displayed and the current speed is preserved. | PASSED |
| `TC-129` | `US-36` | Clicking the pause simulation button sends a backend command and confirms the paused state | Clicking the pause simulation button sends a backend command and confirms the paused state. | PASSED |
| `TC-130` | `US-14` | API is called and dashboard updates when DIVERT POWER is clicked | API is called and dashboard updates when DIVERT POWER is clicked. | PASSED |
| `TC-131` | `US-14` | API is called and dashboard updates when TOGGLE SOLAR PANELS is clicked | API is called and dashboard updates when TOGGLE SOLAR PANELS is clicked. | PASSED |
| `TC-132` | `US-14` | API is called and dashboard updates when DEPLOY PAYLOAD is clicked | API is called and dashboard updates when DEPLOY PAYLOAD is clicked. | PASSED |
| `TC-133` | `US-36` | Clicking the settings button opens the settings menu and pauses the simulation | Clicking the settings button opens the settings menu and pauses the simulation. | PASSED |
| `TC-134` | `US-13` | Clicking change mode and ending the session opens the mode selection page | Clicking change mode and ending the session opens the mode selection page. | PASSED |
| `TC-135` | `US-13` | Clicking change mode and cancelling ending the session keeps the session and the settings menu open | Clicking change mode and cancelling ending the session keeps the session and the settings menu open. | PASSED |
| `TC-136` | `US-13` | Clicking the log out button clears the session and opens the login page | Clicking the log out button clears the session and opens the login page. | PASSED |
| `TC-137` | `US-13` | Clicking the resume button closes the settings menu and resumes the simulation | Clicking the resume button closes the settings menu and resumes the simulation. | PASSED |
| `TC-138` | `US-33` | Clicking the latitude/longitude lines check box toggles the lines on the map | Clicking the latitude/longitude lines check box toggles the lines on the map. | PASSED |
| `TC-139` | `US-32` | Clicking the satellite orbit lines check box toggles the orbit lines on the map | Clicking the satellite orbit lines check box toggles the orbit lines on the map. | PASSED |
| `TC-140` | `US-13` | The frontend successfully fetches and displays satellite and ground station data on load | The frontend successfully fetches and displays satellite and ground station data on load. | PASSED |
| `TC-141` | `US-13` | Clicking the back button and ending the session opens mode selection | Clicking the back button and ending the session opens mode selection. | PASSED |
| `TC-142` | `US-13` | Clicking the back button and cancelling ending the session keeps the session running | Clicking the back button and cancelling ending the session keeps the session running. | PASSED |
| `TC-143` | `US-18` | Scenario #1 shows the briefing and launches a satellite from the scenario's launch site | Scenario #1 shows the briefing and launches a satellite from the scenario's launch site. | PASSED |
| `TC-144` | `US-18` | Free play does not load a scenario | Free play does not load a scenario. | PASSED |
| `TC-145` | `US-18` | Loads and displays the debrief associated with the session ID | Loads and displays the debrief associated with the session ID. | PASSED |
| `TC-146` | `US-18` | If there is no session ID in the URL, use the stored session ID and presents a failed mission | If there is no session ID in the URL, use the stored session ID and presents a failed mission. | PASSED |
| `TC-147` | `US-18` | If no session ID is available, show an error and do not request a debrief | If no session ID is available, show an error and do not request a debrief. | PASSED |
| `TC-148` | `US-18` | If loading the debrief fails, show an error | If loading the debrief fails, show an error. | PASSED |
| `TC-149` | `US-18` | If the debrief request is rejected, show an error | If the debrief request is rejected, show an error. | PASSED |
| `TC-150` | `US-18` | Clicking the return to mode selection button clears the active session | Clicking the return to mode selection button clears the active session. | PASSED |
| `TC-151` | `US-18` | Clicking the global leaderboard button navigates to the leaderboard | Clicking the global leaderboard button navigates to the leaderboard. | PASSED |
| `TC-152` | `US-27` | Clicking the start button disables mode and logout controls while a session is starting | Clicking the start button disables mode and logout controls while a session is starting. | PASSED |
| `TC-153` | `US-30` | Clicking the start button shows the server message and re-enables controls when session creation fails | Clicking the start button shows the server message and re-enables controls when session creation fails. | PASSED |
| `TC-154` | `US-30` | When a session creation request fails, an error message is displayed | When a session creation request fails, an error message is displayed. | PASSED |
| `TC-155` | `US-27` | Clicking the logout button clears authentication and session data | Clicking the logout button clears authentication and session data. | PASSED |
| `TC-156` | `US-30` | Clicking the global leaderboard button navigates to the leaderboard screen | Clicking the global leaderboard button navigates to the leaderboard screen. | PASSED |
| `TC-157` | `US-36` | Resumes the simulation before returning to it once the action succeeds | Resumes the simulation before returning to it once the action succeeds. | PASSED |
| `TC-158` | `US-36` | Back returns to the settings menu without resuming | Back returns to the settings menu without resuming. | PASSED |
| `TC-159` | `US-36` | Resume Simulation button is not shown when creating an asset fails | Resume Simulation button is not shown when creating an asset fails. | PASSED |
| `TC-160` | `US-36` | If resuming the simulation fails, an error is displayed | If resuming the simulation fails, an error is displayed. | PASSED |
| `TC-166` | `US-38` | Playing as a guest warns that progress isn't saved and opens mode selection | Guest mode displays the unsaved-progress warning, creates a guest session, and opens mode selection. | PASSED |
| `TC-167` | `US-38` | Mode selection shows no guest notice for signed-in users | Signed-in users see no guest-mode notice. | PASSED |
| `TC-168` | `US-38` | Leaving guest mode deletes the guest account on the server | Leaving guest mode requests guest-account deletion and clears guest authentication data. | PASSED |
| `TC-169` | `US-38` | A guest's debrief is shown from the result handed over when the session ended | The guest debrief uses the session-end result and does not request the deleted session's debrief from the backend. | PASSED |
| `TC-170` | `US-35` | In free play, choosing Johnson Space Center fills in its location | Selecting the Johnson Space Center preset fills its name, coordinates, and altitude into the ground-station form. | PASSED |
| `TC-171` | `US-35` | In free play, choosing Kennedy Space Center fills in its location | Selecting the Kennedy Space Center preset fills its name, coordinates, and altitude into the ground-station form. | PASSED |
| `TC-172` | `US-35` | Presets are not offered outside free play | Ground-station location presets are unavailable in scenario mode. | PASSED |
## 3. Test Implementation & Execution
This section provides a high level overview of the CI/CD pipeline and the frontend and backend test suites.
### 3.1 Frontend Test Implementation
* **Implementation Status:**
  * 79/79 completed and passing
* **Execution Instructions:**
  * Navigate to ./Frontend and execute the following command (this will run all frontend tests, not just the tests in this section):
  ```bash
    npm test
  ```
### 3.2 Backend Test Implementation
* **Implementation Status:**
  * 93 completed and passing
* **Execution Instructions:**
  * Navigate to ./Backend and execute the following command (this will run all backend tests, not just the tests in this section):
  ```bash
    ./mvnw.cmd test
  ```
### 3.3 CI/CD Pipeline Integration
The CI/CD pipeline is an easy way to test the code before deploying anything into production. We used GitHub Actions for this since it integrates seamlessly with our GitHub repository. To set it up, I set up GitHub actions in the online repository, installed the service on my personal home lab server, and created a deploy.yml file inside the ./.github/workflows directory to define the test environment and what tests to run.
* **CI/CD Configuration File:**
  * You can find the deploy.yml file [here](../.github/workflows/deploy.yml)
* **CI/CD Workflow:**
  * First, the file sets up a trigger, which is any time a push or pull request happens on the main branch
  * Then, the frontend environment is set up and the tests are run
  * Next, the backend environment is set up and the tests are run
  * If all tests are successful, deployment begins by setting the environment variables, cd-ing into the root directory, git pulling the updated code, building the image, and pruning the old one
## 4. Test Results & Quality Analysis
In this section we will discuss the final results of our tests and code quality. The first two sections describe the native code coverage reports for the backend and frontend, while the final section provides an analysis of our test coverage progress as we progressed through each sprint cycle.
### 4.1 Test Frontend Execution Summary and Code Coverage Report
Below is the summary of the frontend tests. You will notice that, although we had a total of 79 tests, and all of them passed, we did not quite reach 100% code covereage, but did achieve coverage of over 70% of all statements and lines. With more time, we would be able to achieve 100% code coverage.
![Frontend Test Execution Summary and Code Coverage Report](../Documentation/Images/Frontend%20Execution%20Summary%20and%20Code%20Coverage%20Report.png)
To run this report yourself, navigate to ./Frontend and execute the command:
```bash
  npx vitest run --coverage --coverage.reporter=text-summary
```
The output will be displayed in the terminal.
### 4.2 Backend Test Execution Summary and Code Coverage Report
Below is the summary of the backend tests. You will notice that, although we had a total of 93 tests, and all of them passed, we did not quite reach 100% code covereage, but did achieve coverage of over 70% of all instructions. With more time, we would be able to achieve 100% code coverage.
![Backend Test Execution Summary and Code Coverage Report](../Documentation/Images/Backend%20Execution%20Summary%20and%20Code%20Coverage%20Report.png)
To run this report yourself, navigate to ./Backend and execute the command:
```bash
  ./mvnw.cmd test
```
Then navigate to ./Backend/target and open the ```index.html``` file.
### 4.3 Test-Related Code Comparison by Sprint
Unfortunately, we did not keep track of test results on a per-sprint basis, so the best way I have to compare our progress in writing and implementings tests is to analyze our GitHub commits and merges. Below is a table that outlines how our test-related code grew over the course of the semester broken down by sprint. You will notice that our test work started slow, peaked in Sprint 3, but held fairly strong throughout Sprint 4 as well.
| Metric | Sprint 1 (Sep 07 – Sep 27) | Sprint 2 (Sep 28 – Oct 18) | Sprint 3 (Oct 19 – Nov 8) | Sprint 4 (Nov 9 – Dec 11) |
| :--- | :--- | :--- | :--- | :--- |
| **Test-Related Commits** | 5 | 14 (13 code + 1 merge) | 16 (15 code + 1 merge) | 12 |
| **Net Lines Added (Test Files)** | +213 (`+213 / -0`) | +753 (`+1,389 / -636`) | +1,910 (`+2,235 / -325`) | +1,575 (`+1,743 / -168`) |
| **Distinct Test Suites Touched** | 3 (2 Backend, 1 Frontend) | 12 (11 Backend, 1 Frontend) | 15 (12 Backend, 3 Frontend) | 11 (3 Backend, 8 Frontend) |
| **Primary Testing Focus** | Initial project setup, Orekit data verification, and first frontend CI/CD test suite | Backend REST APIs, input validation, WebSockets, and communication simulation | Scenario engine, numerical orbit propagation, multi-user/multi-simulation support, and auth | Frontend screen coverage (`AssetScreens`, `MissionDebrief`, `ModeSelection`, `leaderboard`), guest mode, and UI polish |
## 5. Requirements Traceability Matrix (RTM)
The table below consolidates the supplied backlog by unique story ID and maps every test ID to its associated story. The table has 7 columns, the first of which is the story ID, followed by the user story description, backlog status, test case IDs, summary of the test cases, number of test cases, and test status
| Story ID | User Story | Backlog Status | Test Case IDs | Test Summary | Count | Test Status |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **US-01** | Create the Spring backend and a basic satellite object with orbit. | Completed | TC-013 | Verifies that the Spring application context loads. | 1 | PASSED |
| **US-02** | Initialize the frontend repository and basic React application. | Completed | None | N/A | 0 | N/A |
| **US-03** | Create and initialize different orbit types. | Completed | TC-008–TC-011, TC-026–TC-032, TC-036–TC-038, TC-045–TC-046, TC-048–TC-050, TC-058–TC-059 | Orbit validation and initialization, custom and standard orbit parameters, launch-site/inclination constraints, orbit-path sampling and refresh, and Earth-intersection rejection. | 21 | PASSED |
| **US-04** | Implement backend satellite commands and state changes. | Completed | TC-001–TC-004, TC-007, TC-034–TC-035, TC-039–TC-044, TC-060–TC-062 | Satellite creation, command behavior, temperature and power, panel and payload operations, update-state preservation, deletion, and missing-satellite handling. | 16 | PASSED |
| **US-05** | Generate real-time telemetry as satellites progress through orbit. | Completed | TC-068, TC-070 | Checks that one satellite failure does not stop fleet updates and that an empty fleet does not publish telemetry. | 2 | PASSED |
| **US-06** | Implement deterministic battery and fuel depletion. | Completed | TC-005–TC-006, TC-033 | Validates battery-level creation boundaries and automatic power-source fallback at depletion. | 3 | PASSED |
| **US-07** | Calculate satellite temperature based on position relative to the Sun. | Completed | TC-076, TC-087 | Tests the thermal calculator and verifies propagated temperature is saved and returned by satellite endpoints. | 2 | PASSED |
| **US-08** | Implement ground stations and satellite contact/range behavior. | Completed | TC-014–TC-025, TC-051–TC-055 | Tests ground-station scoping, creation/update/deletion rules, duplicate names, contact-window cleanup and refresh, and launch-site validation. | 17 | PASSED |
| **US-09** | Provide a REST API for application data. | Completed | None | N/A. | 0 | N/A |
| **US-10** | Provide a WebSocket API for real-time telemetry. | Complete | TC-074–TC-075 | Tests full telemetry broadcasts and handling of failed or closed clients. | 2 | PASSED |
| **US-11** | Display Earth and ground stations in the frontend. | Completed | None | N/A | 0 | N/A |
| **US-12** | Display satellites orbiting Earth in the frontend. | Completed | None | N/A | 0 | N/A |
| **US-13** | Display satellite telemetry in the mission-control dashboard. | Completed | TC-134–TC-137, TC-140–TC-142 | Tests dashboard data loading and settings, resume, logout, change-mode, and back-navigation flows. | 7 | PASSED |
| **US-14** | Provide frontend controls for satellite commands. | Completed | TC-130–TC-132 | Tests dashboard updates and API calls for diverting power, toggling solar panels, and deploying payload. | 3 | PASSED |
| **US-15** | Let users select satellites and view their data. | Completed | None | N/A | 0 | N/A |
| **US-16** | Persist application objects in PostgreSQL. | Completed | None | N/A | 0 | N/A |
| **US-17** | Store telemetry in DynamoDB. | Descoped | None | Story was descoped; no test cases are mapped to it in Section 2. | 0 | N/A |
| **US-18** | Implement missions and scenarios, including objectives and events. | Completed | TC-047, TC-056–TC-057, TC-063–TC-066, TC-077–TC-086, TC-143–TC-151 | Tests scenario validation and lifecycle, launch-site rules, event and objective evaluation, mission flows, debriefs, and leaderboard navigation. | 26 | PASSED |
| **US-19** | Deploy the frontend. | Completed | None | No deployment test cases are listed in Section 2. | 0 | N/A |
| **US-20** | Deploy the backend. | Completed | None | No deployment test cases are listed in Section 2. | 0 | N/A |
| **US-21** | Deploy the REST API. | Completed | None | No deployment test cases are listed in Section 2; API tests are mapped to their associated stories there. | 0 | N/A |
| **US-22** | Deploy the WebSocket API. | Completed | None | No deployment test cases are listed in Section 2. | 0 | N/A |
| **US-23** | Let users lock onto a satellite and follow its trajectory. | Completed | None | N/A | 0 | N/A |
| **US-24** | Simulate communications between satellites and ground stations. | Descoped | None | Story was descoped; no test cases are mapped to it in Section 2. | 0 | N/A |
| **US-25** | Determine and predict when satellites are in ground-station communication range. | Completed | TC-067, TC-071–TC-073, TC-088 | Tests use of simulated time, daily contact predictions, handling of invalid satellites, cleanup of past windows, and recording of passes already in progress. | 5 | PASSED |
| **US-26** | Display a countdown to when a satellite enters or leaves communication range. | Completed | None | N/A | 0 | N/A |
| **US-27** | Provide a login page and authentication flows. | Completed | TC-117–TC-121, TC-152, TC-155 | Tests login routing, expired and saved tokens, logout, and controls while a session is starting. | 7 | PASSED |
| **US-28** | Provide a leaderboard page. | Completed | TC-109–TC-110, TC-122–TC-126 | Tests leaderboard tabs and stats, empty/error states, and back-navigation from debrief. | 7 | PASSED |
| **US-29** | Provide an achievements page. | Descoped | None | Story was descoped; no test cases are mapped to it in Section 2. | 0 | N/A |
| **US-30** | Provide a scenario-selection screen. | Completed | TC-111–TC-112, TC-153–TC-154, TC-156 | Tests starting Free Play or Scenarios, handling session-creation failures, and leaderboard navigation. | 5 | PASSED |
| **US-31** | Provide controls to change simulation speed. | Completed | TC-012, TC-069, TC-127–TC-128 | Tests speed validation, backend updates, fleet-wide advancement, and UI error handling. | 4 | PASSED |
| **US-32** | Visualize satellite orbit paths in the frontend. | Completed | TC-139 | Tests toggling satellite orbit lines on the map. | 1 | PASSED |
| **US-33** | Visualize latitude and longitude lines in the frontend. | Completed | TC-138 | Tests toggling latitude/longitude grid lines on the map. | 1 | PASSED |
| **US-34** | Let users create and delete satellites in the frontend. | Completed | TC-089–TC-090, TC-093–TC-104, TC-113–TC-114 | Tests satellite form navigation and validation, create/delete operations, and resulting mission-control updates. | 16 | PASSED |
| **US-35** | Let users create and delete ground stations in the frontend. | Completed | TC-091–TC-092, TC-105–TC-108, TC-115–TC-116, TC-170–TC-172 | Tests ground-station form navigation and validation, create/delete operations, mission-control updates, and free-play-only location presets. | 11 | PASSED |
| **US-36** | Provide pause and settings menus and resume behavior. | Completed | TC-129, TC-133, TC-157–TC-160 | Tests pausing through controls, resuming after actions, returning without resuming, and resume/error handling. | 6 | PASSED |
| **US-37** | Support multiple users and simulations. | Completed | TC-163 | Confirms that ending a registered user's session preserves the completed session and leaderboard entry. | 1 | PASSED |
| **US-38** | Provide guest mode without saving user progress or statistics. | Completed | TC-161–TC-162, TC-164–TC-169 | Tests guest session/debrief cleanup and mode switching, guest deletion and username rules, guest UI flow and debrief behavior, and the guest notice shown to users. | 8 | PASSED |
| **US-39** | Make the UI functional on mobile devices. | Completed | None | N/A | 0 | N/A |
## 6. Conclusion & Overall Code Quality Assessment
In conclusion, we achieved over 70% code coverage in both our frontend and backend test suites. We completed unit tests, system / integration tests, and user acceptance testing. Because of this high rate of test coverage, and through our own personal testing of the application, we are confident in the quality of our code. The application we have built is robust, fully featured, and contains few, if any, bugs. Unfortunately, we were not able to do any real user testing outside of ourselves, but we still believe the application is easy to navigate and will leave the user wanting to return to the application.</br>
Over the past 14 or so weeks, we have learned a lot about what goes into a project of this scale. We learned the importance of starting strong because we had a slow start. This hurt us in that we had to do a lot of test case coding in the final few weeks of the class rather than doing more towards the beginning. We also learned the importance of a user experience vision and documenting things like the frontend early on because we did not do these things. We did not have a defined user experience vision or a design template, which made designing the user interface slower and more cumbersome. However, because we were a small team and worked so well together, we were able to overcome these deficiencies and produce a high quality product. Overall, we are very proud of the work we have done and the application we created.