
<div align="center">

## **🌟 Deliverable 1**
***
## ***1. Introduction***

</div>

### ***1.1 Product Perspective***


NearBeats is a standalone web-based platform designed to promote local and emerging musicians by providing fair visibility through unbiased recommendations. It operates independently and does not belong to a larger system. However, it interacts with users, external services, and infrastructure as described below: 

**a) System Interfaces**

 NearBeats is a client-server application where: 

-The frontend (user interface) runs in a web browser (e.g., Chrome, Firefox). 

 -The backend (server, database, and business logic) is hosted on a local service. 

Optional deployment in the cloud can be used for public access and presentation of the project. 

-The system does not directly integrate with other platforms but may include future API-based integrations. 

**b) User Interfaces** 

-Web-based UI accessible via browsers. 

- Key UI components: 

- Login/Registration (for artists and listeners). 

- Music Player (play, pause, like, save). 

- Search & Filters (by genre, emotion, release date). 

- Artist Dashboard (upload songs, view play counts). 

- User Profiles (favorites, playlists, followed artists). 

**c) Hardware Interfaces**

- Client-side: Works on standard devices (PCs, laptops, phones) with a  browser. 

- Server-side: Runs locally during development. 

Optional cloud hosting: Can be used for external access or project demonstration if needed.  

**d) Software Interfaces**

-Backend: Django (Python) + DataBase 

- Frontend: Bootstrap (HTML, CSS, JavaScript). 

External Dependencies: 

- Audio Processing: Libraries for MP3 handling (e.g., FFmpeg). 


**e) Communications Interfaces**

-HTTP/HTTPS for web requests. 

-API (for external services planned in the future). 

- WebSockets (optional, for real-time notifications). 

**f) Memory**

The system doesn't require a lot of memory. On the client side, it only requires enough memory to temporarily store uploaded data (song lists, browser cache). On the server, songs and user accounts are stored in databases. 

**g) Operations**

The system operates 24/7 while the server is active. Users need to log in to the website to access and interact with additional functionalities. 

**h) Site Adaptation Requirements**

Localization: Supports Spanish(Medellín-focused). 

Scalability: Responsive design. 

<br></br>
### ***1.2 Product functions***
Create an account, log in, and log out.

Play music, upload songs, and add them to playlists.

Share songs and playlists.

View artist profiles, songs, play counts, and monthly listener stats.

Search for songs, get random song recommendations, and filter by genre or mood.

Follow artists.

View top artist rankings by genre.

<br></br>

<div align="center">

## ***2. References***

</div>
 lo del punto 2

<div align="center">

## ***3. Specific requirements***

</div>

### ***3.3 Logical database requirements***

DB-01 – The database must store user roles (artist or listener) in the User entity, since certain functionalities (uploading music, viewing play count graph) are exclusive to artists (related to R-07, R-18, R-19). 

DB-02 – The database must allow one artist to upload many songs, and a song can also belong to multiple artists, creating a many-to-many relationship. (related to R-18, R-21). 

DB-03 – The database must store Likes in a many-to-many relationship between Users and Songs, since a user can like multiple songs and each song can be liked by multiple users (related to R-01). 

DB-04 – The database must store Filters (genre, emotion, release date) as attributes of the Song entity, since they are essential for search and recommendation functionalities (related to R-11, R-14, R-16). 

DB-05 – The database must store PlayCounts as a one-to-one relationship with Songs, allowing the system to track and display the number of times each song is played (related to R-07, R-20). 

DB-06 – The database must store Playlist information in a one-to-many relationship with Users, since a user can create multiple playlists (related to R-03, R-23). 

DB-07 – The database must store Follow relationships as a many-to-many relationship between Users, since listeners can follow multiple artists and artists can have many followers (related to R-10, R-22). 
  
DB-08 – The database must store Notifications linked to followed artists and new releases, allowing the system to alert users when a followed artist publishes a new song (related to R-13). 

<div align="center">

## ***4. Video***

</div>

 