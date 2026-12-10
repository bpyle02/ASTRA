# SWENG 894 - Software End-User Documentation
**Project Name** — ASTRA</br>
**Group 12** — Brandon Pyle & Chris Allen</br>
**Date** — 12/11/26
## 1. Product Overview
ASTRA is a fully-featured, web-based application that simulates ground control stations launching and communicating with satellites. The application supports the ability to create multiple ground stations and multiple satellites. Satellites are launched from a selected ground station into one of multiple predefined orbits (or define a custom orbit). Users can play in "free play" mode, that gives them full freedom, or they can choose a predefined scenario, which includes pre-defined ground stations, satellites, and objectives that are tracked in a global leaderboard.
This application is meant to be used by hobbyists, enthusiasts, and ground station control trainees.
## 2. System Prerequisites
Listed here are each of the major system prerequisites along with a link to the installation guide and a description of each.
 - Docker
   - Docker is used to containerize the frontend, backend, and database and streamline the startup, logging, and updating process
   - [Install Link](https://github.com/WCSCourses/index/blob/main/Docker_guide.md)
 - Docker Compose
   - Docker compose is used to create a simple file that allows the user to easily spin up all three containers with one command
   - [Install Link](https://docs.docker.com/compose/install/)
 - PostgreSQL 15 (use docker compose to install)
   - PostgreSQL is a popular database that fits our needs well for this project
 - Java 21
   - Java will be used for the backend of this project
   - [Install Link](https://www.oracle.com/java/technologies/downloads/)
 - Springboot
   - Springboot handles the project structure
   - [Install Link](https://docs.spring.io/spring-boot/installing.html)
 - Orekit
   - Orekit is a flight dynamics library used by many of the top aerospace companies and is the current standard in the field
   - [Install Link](https://www.orekit.org/download.html)
 - Maven
   - Maven is used for testing and package management
   - [Install Link](https://maven.apache.org/install.html)
 - Node 24
   - Node will be used as the backbone of the frontend
   - [Install Link](https://nodejs.org/en/download)
 - React (clone the repo and use ```npm i```)
   - React is the standard in terms of frontend libraries
 - Vite (clone the repo and use ```npm i```)
   - Vite is used to aide in development by speeding things up and making processes more streamlined
 - Vitest (clone the repo and use ```npm i```)
   - Vitest is vite's testing library
 - NPM
   - NPM is the node package manager, which will be used to install and manage all the frontend dependencies
   - [Install Link](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
## 3. Installation and Configuration Instructions
### 3.1 Docker Compose
 1. Install the prerequisites listed above
 2. Create .env files and define all required variables
    1. There are 3 .env files, one in ./Backend, one in ./Frontend, and one in the root folder. If you are running locally, use the .env.example.local file as a guide. Each .env.example file includes commented instructions to follow.
 3. Build the Docker Compose services:

    ```bash
    docker compose build
    ```

 4. Start the Docker Compose services:

    ```bash
    docker compose up -d
    ```

 5. Navigate to http://localhost:4001 to view the webapp
### 3.2 Standalone Backend
 1. Navigate to ./Backend
 2. Create .env files and define all required variables
    1. There are 3 .env files, one in ./Backend, one in ./Frontend, and one in the root folder. If you are running locally, use the .env.example.local file as a guide. Each .env.example file includes commented instructions to follow.
 3. Load .env values to the system
    1. Windows:

       ```powershell
       Get-Content .env | Where-Object { $_ -match '^([^#=]+)=(.*)$' } | ForEach-Object { [System.Environment]::SetEnvironmentVariable($matches[1].Trim(), $matches[2].Trim(), 'Process') }
       ```

    2. Mac/Linux:

       ```bash
       set -a && source .env && set +a
       ```

 4. Compile new changes:

    ```bash
    ./mvnw clean compile
    ```

 5. Run the backend
    1. Windows:

       ```powershell
       ./mvnw.cmd clean spring-boot:run
       ```

    2. Mac/Linux:

       ```bash
       ./mvnw clean spring-boot:run
       ```

### 3.3 Standalone Frontend
 1. Navigate to ./Frontend
 2. Install the dependencies:

    ```bash
    npm i
    ```

 3. Create .env files and define all required variables
    1. There are 3 .env files, one in ./Backend, one in ./Frontend, and one in the root folder. If you are running locally, use the .env.example.local file as a guide. Each .env.example file includes commented instructions to follow.
 4. Run the development environment:

    ```bash
    npm run dev
    ```

 5. Build for production:

    ```bash
    npm run build
    ```
## 4. Application Features
The following are all of the major features of the ASTRA application.
### 4.1 Authentication & Access
 - Account Login & Sign-Up: Users can create an account to save their progress and track their stats.
 - Guest Mode: Users can log in with a temporary guest account to use the application without saving their progress or stats.
 - Main Navigation: Users can choose between Free Play mode and Scenario mode, or view the Leaderboard after logging in.
### 4.2 Simulation & 3D Visualization
 - 3D Mission Control View: Cesium/Resium is used to visualize the Earth, satellites, and ground stations in three dimensions on the mission control screen.
 - 3D Camera Controls: Users can manipulate the 3D view using either standard mouse/keyboard controls or the on-screen control menu in the bottom-right corner.
 - Simulation Speed Controls: Users can adjust the simulation speed between 1x (real-time), 2x, and 10x using the left-side dashboard.
 - Settings Menu: Users can access application settings from the top menu bar. These settings include the ability to show or hide the orbit and latitude/longitude lines, change modes, and log out
### 4.3 Satellite & Ground Station Management
 - Asset Selection: Users can select both a ground station and a satellite. Whichever satellite is selected will have its live telemetry stats appear on the left side menu. Whichever ground station is selected determines where the commands to the satellite are being sent from. Commands can only be sent when the selected satellite is in range of the selected ground station.
 - Live Telemetry: Users can view real-time telemetry data for the currently selected satellite on the left-side dashboard. This includes things like velocity, altitude, battery capacity, fuel capacity, temperature, etc.
 - Range Countdown & Command Gating: Users can view the countdown timer, which indicates how much time is left until the satellite goes in or out of range of the selected ground station. As previously stated, commands can only be sent while in range.
 - Command Controls: Users can send satellite commands when in range using the command buttons in the top menu bar. Commands include toggling the solar panels, releasing the payload, and diverting the power. The status of these commands is shown in the left side menu under the real time telemetry.
 - Asset Creation & Deletion: Users can open the asset management menu from the top menu bar to create custom or preset ground stations and satellites, or delete existing assets.
### 4.4 Scenarios & Scoring
 - Free Play Mode: Users can run an open-ended simulation with full control over assets and parameters.
 - Scenario Mode: users can access the mission control view with an additional scenario panel containing a mission selector, mission briefing, objectives list, and start button.
 - Timed Missions & Scoring: Users can start a mission after entering the scenario mode by selecting their desired mission and clicking the start button. Each mission is timed and features unique assets and objectives that must be completed before the time runs out. If the user finishes before time expires they will receive full completion credit, earning 500 points for mission completion, 100 points per completed objective, and up to 100 bonus points based on completion speed.
 - Leaderboard: View player stats for a selected scenario including best time, score, and username.
## 5. User Story Instructions
 - US-01 - Create Spring (Java) backend repo and create basic satellite object with orbit
   - Step 1: Initialize the Java Spring Boot repository
   - Step 2: Create the Satellite model class and define orbital properties
   - Step 3: Build and run the application
 - US-02 - Frontend repository is initialized on GitHub, basic React structure is created, and initial commit is pushed
   - Step 1: Initialize the React repository using Vite
   - Step 2: Build and run the application
   - Step 3: Push the code to the Github repo
 - US-03 - Create various orbits for backend system to model (LEO, HEO, etc.)
   - Step 1: Define orbit types such as LEO, HEO, etc.
   - Step 2: Implement initialization logic so satellites are placed in a proper orbit when created
 - US-04 - Create various commands in backend system to change altitude, speed, position, deploy payload, etc.
   - Define commands including deploy payload, toggle solar panels, etc.
   - Create API route definitions for each command and telemetry
 - US-05 - Create real-time telemetry logs from the satellite as it progresses through its orbit
   - Create a telemetry payload that contians all relevant telemetry data including altitude, velocity, battery level, etc.
   - Set up a simulation loop that gets the telemetry data from the api once every second
 - US-06 - Create deterministic method for battery/fuel depletion
   - Define a function that simulates battery and fuel depletion of a stallite in real time
   - Create an API route definition to get this data
   - Include this data in the real-time telemetry logging system
 - US-07 - Create logic for how temperature is calculated based on satellites positioning to the sun
   - Define a function that simulates the temperature of the satellite in real time
   - Create an API route that definition to get this data
   - Include this data in the real-time telemetry logging system
 - US-08 - Create ground station objects and logic to determine when satellite is in range/in contact to send commands
   - Step 1: Create the Ground Station model class and define orbital properties
   - Step 2: Develop logic using Orekit to determine if a satellite is in range of the Ground Station
   - Step 3: Develop logic to restrict any commands from being sent while the satellite is out of range
 - US-09 - Create REST API via SpringBoot to send data that does not change regularly
   - Step 1: Develop API routes for getting and setting all variables, creating and deleting satellites and ground stations, etc.
 - US-10 - Create Websocket API to send real-time telemetry data to the front-end
   - Step 1: Create a websocket and update the backend code to utilize it for live telemetry data instead of the REST API
   - Step 2: Update the frontend code to connect to the websocket and utilize its data instead of the REST API
 - US-11 - Create 3D visual representation of Earth and ground stations in the front-end
   - Step 1: Install Cesium/Resium
   - Step 2: Initialize the viewer
   - Step 3: Create dynamic objects to display the ground stations
 - US-12 - Create 3D visual representation of satellites orbiting the Earth in the front-end
   - Step 1: Download the 3D satellite model from NASA
   - Step 2: Update Cesium to create a new dynamic object for the satellites
   - Step 3: Update the satellite object to use the 3D satellite model
 - US-13 - Create mission control dashboard displaying various telemetry data as the satellites progresses through its orbit in the front-end
   - Step 1: Design a side menu to display the telemetry data
   - Step 2: Update the code to conntect to the websocket and display it on the side menu
 - US-14 - Create command buttons to send commands to a satellite when it is in range of the ground station in the front-end
   - Step 1: Design a nav-style menu with buttons for each of the satellite commands
   - Step 2: Update the code to send API commands whenever one of the command buttons are clicked
   - Step 3: Add logic to display an error message from the backend when the satellite is out of range
 - US-15 - Create visual way to select different satellites and see their data
   - Step 1: Add a section to the side menu to display a button for each satellite and ground station
   - Step 2: Add logic to display the live telemetry data of the selected satellite
   - Step 3: Add logic to update the selected ground station when one is clicked and make sure that the commands are linked to the selected ground station as well as the countdown for when the satellite is in/out of range
 - US-16 - Create Postgres database to track persistent objects
   - Step 1: Initialize the postgres database
   - Step 2: Update Java backend models, DTOs, etc. to utilize the database for storage
 - ~~US-17 - Create Dynamo DB to track telemetry data~~
 - US-18 - Create logic for various missions/scenarios
   - Step 1: Create new classes and objects in the backend to define the scenarios, assets in use, and goals
   - Step 2: Update the frontend to display a scenario selection menu
   - Step 3: Update the frontend to display scenario assets and play out the scenario when the user clicks the start button
 - US-19 - Deploy front-end via self-hosted server or AWS Amplify
   - Step 1: Clone the repo onto the server
   - Step 2: Update the .env files to utilize the .env.example.prod format
   - Step 3: Start the server using docker compose
   - Step 4: Set up cloudflare tunnels and connect it to your domain
   - Step 5: Add a Cloudflare tunnel for both the frontend and the backend
   - Step 6: Access the webapp via the domain to test that it works
 - US-20 - Deploy back-end via self hosted server or via Dockerized container on AWS ECS
   - Step 1: Same as above
   - Step 2: Update the CORS config in the backend to include your URL
 - US-21 - Deploy REST API via self-hosted server or via AWS API Gateway
   - Step 1: Same as above
 - US-22 - Deploy Websocket API via self-hosted server or via AWS infrastructure
   - Step 1: Same as above
 - US-23 - Create the ability to ‘lock on’ to a satellite from the UI so the view follows the trajectory of the satellite
   - Step 1: Configure Cesium/Resium to lock the camera onto the satellites when clicked
 - ~~US-24 - Create a function in the backend that simulates communication between the satellites and the ground stations~~
 - US-25 - Create a function that determines whether or not a ground station is in communication range of a satellite at a given moment in time
   - Step 1: Modify the existing satellite and ground station files to include a calculation of communication windows
   - Step 2: Expose that data via the API
 - US-26 - Create a UI element that indicates time until the selected satellite is in or out of communication range
   - Step 1: Update the frontend to pull the data from the API and display it
 - US-27 - Create a login page
   - Step 1: Create the login page without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-28 - Create a leaderboard page
   - Step 1: Create the leaderboard page without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-29 - Create an achievements page
   - Step 1: Create the achievements page without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-30 - Create a scenario selection screen
   - Step 1: Create the scenario selection page without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-31 - Create buttons on the frontend that allow user to speed up the simulation
   - Step 1: Update the backend to include the ability to change the simulation speed
   - Step 2: Expose this functionality over the API
   - Step 3: Update the frontend to display a button or buttons that call the API and modify the speed of the simulation when clicked
 - US-32 - Create a visualization of the satellite orbit paths in the frontend
   - Step 1: Add functionality to the backend to calculate the full orbital path
   - Step 2: Expose this data to the frontend
   - Step 3: Access this data from the frontend and use Cesium/Resium to display it
 - US-33 - Create a visualization of the latitude and longitude lines in the frontend
   - Step 1: Install graticule and configure it to display latitude and longitude lines over the Cesium/Resium globe
 - US-34 - Create a frontend page to allow users to create/delete satellites
   - Step 1: Create the create and delete satellite pages without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-35 - Create a frontend page to allow users to create/delete ground stations
   - Step 1: Create the create and delete ground station pages without styling
   - Step 2: Update the app router to enable routing between pages
   - Step 3: Add styling
 - US-36 - Implement a pause button and pause menu
   - Step 1: Update the backend to include the ability to pause and resume the simulation
   - Step 2: Expose the ability to toggle the play/pause status of the simulation over the API
   - Step 3: Update the frontend with a play/pause button that calls the API when clicked
 - US-37 - Implement multi-user and multi-simulation support
   - Step 1: Update the backend user management code to support multiple users
   - Step 2: Update the backend to support logging in a signing up
   - Step 3: Update the backend files to utilize unique user IDs, session IDs, and simulation IDs
   - Step 4: Update the frontend to enable user logging in and signing up
 - US-38 - Implement a guest mode to allow users to play without creating an account
   - Step 1: Update the backend to create temporary guest user accounts if a user does not create an account
   - Step 2: Update the frontend to include a guest login option
 - US-39 - Update UI to be functional on mobile devices
   - Step 1: Update the frontend to include responsive techniques to make the application usable via mobile devices
## 6. Screenshots and Visuals
Pictured below are screenshots of all major pages within the application 
### Login Screen
![Login Screen](./Images/Login%20Screen.png)
### Main Menu Screen
![Main Menu Screen](./Images/Main%20Menu%20Screen.png)
### Main Menu Screen - Guest
![Main Menu Screen - Guest](./Images/Main%20Menu%20Screen%20-%20Guest.png)
### Free Play Screen
![Free Play Screen](./Images/Free%20Play%20Screen.png)
### Assets Screen
![Assets Screen](./Images/Assets%20Screen.png)
### Create Ground Station Screen
![Create Ground Station Screen](./Images/Create%20Ground%20Station%20Screen.png)
### Delete Ground Station Screen
![Delete Ground Station Screen](./Images/Delete%20Ground%20Station%20Screen.png)
### Create Satellite Screen
![Create Satellite Screen](./Images/Create%20Satellite%20Screen.png)
### Delete Satellite Screen
![Delete Satellite Screen](./Images/Delete%20Satellite%20Screen.png)
### Settings Menu
![Settings Menu](./Images/Settings%20Menu.png)
### End Session Confirmation Menu
![End Session Confirmation Menu](./Images/End%20Session%20Confirmation%20Menu.png)
### Scenario Screen 1
![Scenario Screen 1](./Images/Scenario%20Screen%201.png)
### Scenario Screen 2
![Scenario Screen 2](./Images/Scenario%20Screen%202.png)
### Mission Success Screen
![Mission Success Screen](./Images/Mission%20Success%20Screen.png)
### Mission Failure Screen
![Mission Failure Screen](./Images/Mission%20Failure%20Screen.png)
### Mission Success Debrief Screen
![Mission Success Debrief Screen](./Images/Mission%20Success%20Debrief%20Screen.png)
### Mission Failure Debrief Screen
![Mission Failure Debrief Screen](./Images/Mission%20Failure%20Debrief%20Screen.png)
### Leaderboard Screen
![Leaderboard Screen](./Images/Leaderboard%20Screen.png)
### Login Screen - Mobile

<img src="./Images/Login%20Screen%20-%20Mobile.png" alt="Login Screen - Mobile" width="50%">

### Main Menu Screen - Mobile

<img src="./Images/Main%20Menu%20Screen%20-%20Mobile.png" alt="Main Menu Screen - Mobile" width="50%">

### Free Play Screen - Mobile

<img src="./Images/Free%20Play%20Screen%20-%20Mobile.png" alt="Free Play Screen - Mobile" width="50%">

### Settings Menu - Mobile

<img src="./Images/Settings%20Menu%20-%20Mobile.png" alt="Settings Menu - Mobile" width="50%"/>

### Scenario Screen 1 - Mobile

<img src="./Images/Scenario%20Screen%201%20-%20Mobile.png" alt="Scenario Screen 1 - Mobile" width="50%">

### Scenario Screen 2 - Mobile

<img src="./Images/Scenario%20Screen%202%20-%20Mobile.png" alt="Scenario Screen 2 - Mobile" width="50%">

## 7. Troubleshooting
When troubleshooting the application, the main things to look out for are correct configuration of environment variables and CORS-related issues. If you are having CORS-related issues, make sure the docker-compose.yml, CorsConfig.java, and application.properties files are all updated. If you have issues with the actual application, the best place to look for logs is the backend logs and the web console.