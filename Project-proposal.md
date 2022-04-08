Overview:
The state of parking at GVSU has been a problem for many students. Parking lots get filled quickly which leaves students driving through lot after lot searching for a spot. It is hard to predict when and which parking lot will be busy. We aim to relieve the inconvenience and stress of finding parking through creating a web application designed to make parking at GVSU easier. The app will feature an overview of all GV parking lots with metrics to show how full they are. The occupancy of the lots will be determined by user reports, as well as the parking lot enforcement. In addition, the app will allow users to create a profile. Users can select their specific parking tag (resident tag, commuter tag, etc.) and see only parking lots that correspond with their tag. Also, voting information will be stored and users can earn badges for consistent voting and participation. The application will be able to use past data to generate a prediction of the current status of the parking lots. This application is mostly targeted towards Grand Valley students and faculty.

Application Architecture:
User authentication system
We will use Firebase’s built-in Google account authentication system to allow users to log in. 
Firebase collections & data-types
See below for collections and more specific details.
We will store general parking lot data (current status, past data) in one collection and user-specific data (parking pass type, vote count, etc.) in the other.
Realtime updates
We will connect React and Firebase to allow for real time updates on parking lot status information.
JavaScript front-end framework
We will be using the VUE front-end framework to style our app and allow for real time data updates.
Charts
We will use a 2D Google Map to highlight parking lots. We will also generate 2D graphs to display parking lot data over time.
CSS
We will style our app using CSS.
Repository
We will be using a repository hosted on GitHub (https://github.com/mkyle625/cis371-semester-project)



