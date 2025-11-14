

<details>
<summary> 🌟 Deliverable 1 </summary>

<div align="center">


# **🌟 Deliverable 1**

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

### ***1.3. User characteristics***

NearBeats’ target group is composed of two main types of users: 

**1. Emerging Local Artists**
 Individuals who produce music and are originally from Medellín. No specific level of formal education is required. These users are expected to have basic knowledge of how to create a profile on a website and upload audio files in MP3 format, so if their original files are in a different format, they should know how to convert them to MP3 before uploading. 


**2. Listeners **
 Users interested in discovering new artists. They are expected to have a general understanding of how to interact with a music streaming platform, such as the concepts of playlists, libraries, etc. However, the intuitive design of our website will further simplify this interaction to ensure accessibility for all users. 

<br></br>

### ***1.4 Limitations***
**a) Regulatory policies**

Although NearBeats is an academic project with no commercial purpose, it functions like a web platform that allows users to explore and play a catalog of songs, as well as access information about specific artists. In a real-world context, this type of system would be subject to regulatory frameworks such as Law 23 of 1982, Law 44 of 1993, and Andean Decision 351 of 1993, which protect the moral and economic rights of authors, performers, and producers. Therefore, any use, distribution, or reproduction of the content must comply with these legal frameworks.

**b) Hardware limitations**

The system may have limitations depending on the capabilities of the client device and server. Factors such as processing speed and server stability can impact the overall performance of the application.

**c) Interfaces to other applications**

Currently, NearBeats does not integrate with external applications. All necessary functionality is contained within the same server and local system.

**d) Parallel operation**

NearBeats has been designed to allow concurrent access by multiple users, both for browsing and database queries, ensuring stable performance in moderate simultaneous use environments.

**e) Audit functions**

In order to facilitate traceability and analysis of user behavior, an audit layer is included that records key actions such as plays, searches, and follows. These records allow for the interpretation of usage trends, artist activity, and engagement with content.

**f) Control functions**

The system has basic administrative control functions, although with limitations. Currently, there is no detailed system of permissions or advanced roles, which restricts the ability to specifically control the actions of different types of users within the platform.

**g) Signal handshake protocols**

Although there are no physical handshakes, the system performs processes similar to internal validation when playing a song. The server verifies the existence of the file, user permissions, and availability. Failures in this synchronization can cause playback errors or loss of status.

**h) Quality requirements**

NearBeats seeks to ensure compatibility, usability, and efficiency. However, limitations may arise on devices with low resources or incompatible browsers. These situations may slightly affect the user experience, but without compromising core functionality.

**i) Criticality of the application**

The critical value of NearBeats lies in its purpose of offering emerging artists a reliable and consistent platform for sharing their music. This highlights the need for a stable, available system with minimal disruption to ensure continuous exposure.

**j) Safety and security considerations**

By being hosted locally and without connection to external services, NearBeats minimizes the risk of cyber attacks. However, this architecture limits the implementation of advanced security mechanisms available through cloud integrations.

**k) Physical/mental considerations**

The NearBeats interface has been designed with accessibility in mind, prioritizing simple and adaptable navigation. This aims to facilitate use by people with physical or cognitive disabilities, promoting an inclusive experience for all users.

<div align="center">

## ***2. References***

</div>

**Input/Output**

**Input**
1. Search for songs with or without filters such as artist, emotion, or genre  
2. Play a song or a playlist  
3. Upload music files (only for artists)  

**Outputs**

- List of search results  
- Audio playback  
- Statistics of their songs and performance  (For Musicians)

Users interact by searching for music, applying filters, and playing songs or playlists. Artists can upload their music files. The platform responds by displaying search results and streaming audio to users, while providing musicians with detailed statistics about their songs' performance.

---

**Supporting or background information that can help the readers of the SRS**

To build the NearBeats system, documents that validate and contextualize the problem of visibility and positioning in the music industry were taken into account:

→UK Intellectual Property Office. (2023). The impact of algorithmically driven recommendation systems on music consumption and production: A literature review. GOV.UK. 
https://www.gov.uk/government/publications/research-into-the-impact-of-streaming-services-algorithms-on-music-consumption/the-impact-of-algorithmically-driven-recommendation-systems-on-music-consumption-and-production-a-literature-review

→Flórez Román, D. (2022). Digital platforms and their role in new urban artists. UNIMINUTO Repository.
https://repository.uniminuto.edu/items/553f65f2-ef47-4adb-a3c9-edf1b49233e5

→ Worldwide Independent Network (WIN). (2023). Independent labels drive artists’ digital success according to Latin American Independent Music Observatory report. 
https://winformusic.org/independent-labels-drive-artists-digital-success-according-to-latin-american-independent-music-observatory-report/ 
Additionally, according to data from Chartmetric, almost 99% of artists registered on that platform remain in the Undiscovered or Developing categories. Only 0.1% reach Mainstream or Superstar levels. This scenario confirms the need for alternatives that promote new talent.

**A description of the problems to be solved by the software**

NearBeats seeks to solve three main problems:

→The low visibility of emerging artists on traditional platforms.

→The lack of access to clear statistics on their musical performance.

→The difficulty audiences have in discovering new genres or independent talent.

**Special packaging instructions**
| Technology           | Brief Description                                                                                          |
|----------------------|-----------------------------------------------------------------------------------------------------------|
| Django               | A Python web framework that enables rapid and secure web application development. Includes ORM, admin interface, and template support. |
| Django Database      | The database system managed by Django’s ORM, allowing easy interaction with relational databases like SQLite, PostgreSQL, or MySQL. |
| Bootstrap            | A CSS and JS library for building responsive and modern user interfaces with pre-built components and styles. |
| JavaScript           | A programming language that adds interactivity and dynamic behavior to web pages, running in the browser. |
| CSS                  | A stylesheet language used to define the visual presentation of HTML documents, including colors, fonts, sizes, and layouts. |

There are no special packaging instructions for the code or media associated with the system. These items are not considered part of the functional requirements.

<div align="center">

## ***3. Specific requirements***

</div>

### ***3.1 Functions***


| Type     | Code   | Requirements |
|----------|--------|--------------|
| Shall    | R-04   | The NearBeats system’s main module shall provide the user with the ability to listen to a song within 1 second. |
|          | R-11   | If the user clicks the "Generate" button on the main module, then the NearBeats system shall display a random song filtered by genre, emotion, release date, or no filter, within 3 seconds. |
|          | R-16   | The NearBeats search bar shall provide the user with the ability to search for songs from title, artist or genre as keywords within 3 seconds. |
|          | R-02.2 | The NearBeats system shall provide the user with the ability to see the library page with all the published songs, within 2 seconds. |
| Should   | R-01   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to like a song, indicating appreciation for the song, within 2 seconds. |
|          | R-02   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to save a song in Favorites within 2 seconds. |
|          | R-02.1 | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to see the list of saved favorites, within 2 seconds. |
|          | R-07   | If the artist is logged in then, the NearBeats system main module should provide the artist with the ability to see the music play count graph within 4 seconds. |
|          | R-09   | While the user is not logged in, the NearBeats main system module should provide the user with the ability to log in within 4 seconds. |
|          | R-14   | If the user applies a filter through the NearBeats search bar, then the recommendation engine should update the list of recommended songs based on the selected genre, release year, or emotion within 3 seconds. |
|          | R-18   | If the user is an artist, then the system should provide the user with the ability to upload songs if and only if the file is in mp3 Format, within 10 seconds. |
|          | R-19   | The NearBeats system should provide the user with the ability to create an account as an artist or listener by entering email, name, password and a role, within 10 seconds. |
|          | R-21   | The NearBeats system should provide the user with the ability to view the list of songs of a selected artist, in their profile, within 2 seconds. |
| Could    | R-03   | If the user is logged in, then the NearBeats system could provide the user with the ability to create a playlist within 2 seconds. |
|          | R-05   | The NearBeats system’s main module could provide the user with the ability to view the artist’s events in their profile within 3 seconds. |
|          | R-06   | The NearBeats system could provide the user with the ability to view the artist’s social media links within 2 seconds. |
|          | R-08   | The NearBeats system could display the artist’s listener count within 3 seconds. |
|          | R-10   | If the user is logged in then, the NearBeats system could provide the user with the ability to follow an artist within 3 seconds. |
|          | R-12   | If the user clicks the share button on a song, then the NearBeats system could generate a public shareable link to that song without requiring the user to be logged in, within 2 seconds. |
|          | R-13   | If a followed artist publishes a new release, then the NearBeats notification service could alert the user within 1 hour of publication. |
|          | R-15   | As soon as the user clicks on a song to view its details, the system could display the release date within 1 second. |
|          | R-17   | If the user is logged in and on the main module, then the NearBeats system could provide direct access to the user’s Favorites and Playlists library through a navigation menu. |
|          | R-20   | The NearBeats system could provide artists and listeners with the ability to view the most listened-to artist ranking by genre, within 2 seconds. |
|          | R-22   | The NearBeats system could provide the artist and listeners with the ability to view the artist’s followers within 2 seconds. |
|          | R-23   | If the user clicks the share button on a playlist, then the NearBeats system could generate a private shareable link to that playlist if and only if the user is logged in, within 2 seconds. |




### ***3.2 Usability requirements***

| Code     | Database Requirement |
|--------|----------------------|
| **UR-01**| The system should display a pop-up message after the user performs actions such as adding a song to a playlist (Favorites or user-created) or sharing one, confirming the action was successfully completed, within 2 seconds. |
| **UR-02** | The system should display a welcome message each time the user logs in, within 2 seconds. |
| **UR-03** | The system could display a personalized greeting (e.g., “Hello, David”) in the main module while the user is logged in, to reinforce session awareness and personalization. |
| **UR-04**  | The system shall maintain visual consistency in design elements (such as buttons, search bars, menus, and color scheme) across all modules to support user expectations and interaction patterns. |
| **UR-05**  | The system should supply an intuitive and simple navigation structure that follows a logical layout, aligned with common models used in current streaming platforms. |

<br></br>

### ***3.3 Logical database requirements***

| Code     | Database Requirement |
|--------|----------------------|
| **DB-01**| The database must store user roles (artist or listener) in the User entity, since certain functionalities (uploading music, viewing play count graph) are exclusive to artists (related to R-07, R-18, R-19). |
| **DB-02** | The database must allow one artist to upload many songs, and a song can also belong to multiple artists, creating a many-to-many relationship. (related to R-18, R-21). |
| **DB-03** | The database must store Likes in a many-to-many relationship between Users and Songs, since a user can like multiple songs and each song can be liked by multiple users (related to R-01). |
| **DB-04**  | The database must store Filters (genre, emotion, release date) as attributes of the Song entity, since they are essential for search and recommendation functionalities (related to R-11, R-14, R-16). |
| **DB-05**  | The database must store PlayCounts as a one-to-one relationship with Songs, allowing the system to track and display the number of times each song is played (related to R-07, R-20). |
| **DB-06**  | The database must store Playlist information in a one-to-many relationship with Users, since a user can create multiple playlists (related to R-03, R-23). |
| **DB-07**  | The database must store Follow relationships as a many-to-many relationship between Users, since listeners can follow multiple artists and artists can have many followers (related to R-10, R-22). |
| **DB-08** | The database must store Notifications linked to followed artists and new releases, allowing the system to alert users when a followed artist publishes a new song (related to R-13). |


<br></br>
### ***3.4 Constraints***

| Code  | Constraint |
|-------|------------|
| **DC-01** | The system shall be developed using Django (Python) and run on Python 3.12. |
| **DC-02** | The database shall use SQLite in development and PostgreSQL in production. |
| **DC-03** | The system shall only accept MP3 files up to 15 MB for music uploads. |
| **DC-04** | CSRF protection shall be enabled across all forms in the platform. |
| **DC-05** | Only open-source packages from PyPI shall be allowed unless approved. |
| **DC-06** | The frontend shall be responsive and work on mobile, desktop, and tablet browsers. |
| **DC-07** | The application shall operate offline locally for development, with optional cloud deployment. |
| **DC-08** | The system shall be licensed under MIT for open reuse and collaboration. |
| **DC-09** | User access to features shall be limited based on role (artist or listener). |
| **DC-10** | Songs uploaded to the platform shall be limited to samples or original content to comply with copyright laws. |

<div align="center">

## ***4. Video***

- https://youtu.be/WWYncwVdlwE

</div>
<br></br>
<div align="center">

 ##  **5. Project management**

| 📂 Section    | 📄 Pages |
|--------------|---------|
| 🏠 Home       | [Go](Home) |
| 📌 Activities | [Go](Activities) |
| 📦 Deliverables | [Go](Deliverables) |
| 📑 Reports   | [Week 1](Reports/Week-1) • [Week 2](Reports/Week-2) • [Week 3](Reports/Week-3) • [Sprint review](Reports/Week-4) |

[Backlog](https://github.com/users/Lauraindabur/projects/3)
</div>


<br></br>

</details>

<details>
<summary> 🌟 Deliverable 2 </summary>

<div align="center">

# **🌟 Deliverable 2**

## ***1. Architecture & Data***



### ***1.1 Deployment Diagram***
![Sin título](https://github.com/user-attachments/assets/8adb60b4-6844-4e69-bd22-8a1b8fbca829)

<br></br>

### ***1.2 Component Diagram***
</div>
<img width="1905" height="409" alt="image" src="https://github.com/user-attachments/assets/d9116746-ae99-43d9-9308-4e4529539aac" />

**Description of the NearBeats Component Diagram**  

The **NearBeats** system is designed to manage users, artists, libraries, and songs in a music platform.  

- **Library:** play, like, save as favorite, share, see library, upload songs, and follow artists.  
  In library, users can play and manage songs, mark them as liked or favorites, share music, and upload new tracks. They can also follow their favorite artists.  

- **User:** signup, login, logout.  
  In user, account creation and authentication are managed.  

- **Main:** search songs, update song list, view random songs, view song of selected artist, and view most-listened category.  
  In main, users can explore songs through search, update the library, get random recommendations, check specific artist songs, and see top categories.  

- **Artist:** see artist graphic, display listeners count.  
  In artist, users can visualize artist statistics, including graphics and listener counts.  

- **Follows:** view artist followers.  
  In follows, users only can see the artist followers, but it is temporary, only for this sprint.  



<br></br>
### ***1.3 Data Model***


</div>

<img  alt="Bases de datos modelo (2)" src="https://github.com/user-attachments/assets/78167409-7d9b-42b5-be53-bd44349e69e8" />




 **Description of the NearBeats Data Model**  

The **NearBeats** database is designed to manage users, artists, and songs in a music platform.  
- **User:** stores login information, name, role (Artist or Listener), and permissions.  
- **User_manager:** defines the custom manager used to handle the creation of users and superusers.  
- **ArtistProfile:** contains additional data of artists such as biography and profile image.  
- **Song:** keeps the main information of each song: title, genre, lyrics, audio file, cover image, mood, creation date, and copyright.  
- **User interactions:**  
  - **Like:** records the “likes” given by users to songs.  
  - **Favorite:** saves the songs marked as favorites by each user.  
  - **SongPlay:** stores the play history, indicating which user listened to which song and when.  



<div align="center">

## ***2. Mock-ups del Sprint 2***

</div>

<br></br>

**🎶 R-20 The NearBeats system could provide artists and listeners with the ability to view the most listened-to artist ranking by genre, within 2 seconds.**

Modulo: Main

1.
<img width="793" height="473" alt="image" src="https://github.com/user-attachments/assets/5312d026-ac4c-477a-9eca-693d4aa108fb" />

2.
<img width="792" height="447" alt="image" src="https://github.com/user-attachments/assets/772f8d74-603d-404b-9839-4bff7056254e" />

3.
<img width="796" height="486" alt="image" src="https://github.com/user-attachments/assets/ecb85c1f-f2ca-42d2-9e1c-7ff8d301219d" />

4.
<img width="730" height="477" alt="image" src="https://github.com/user-attachments/assets/475103d8-7289-4152-8258-b7c85ac17d0f" />

<br></br>

**🎶 R-21 The NearBeats system should provide the user with the ability to view the list of songs of a selected artist, in their profile, within 2 seconds.**

Modulo: Artist

1.
<img width="797" height="445" alt="image" src="https://github.com/user-attachments/assets/122119db-8a38-4b0e-8c7c-5d3e0572f0bd" />

2.
<img width="702" height="478" alt="image" src="https://github.com/user-attachments/assets/3aa86105-4f3b-47f8-b31e-237925a3aadb" />

3.
<img width="706" height="471" alt="image" src="https://github.com/user-attachments/assets/f13d075e-511c-46ee-a072-76fe29aafcd7" />

4.
<img width="704" height="420" alt="image" src="https://github.com/user-attachments/assets/4008aedd-6f05-4df5-aad1-3cdfca6533bb" />

<br></br>


**🎶 R-02 If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to save a song in Favorites within 2 second**

**Library Module**

1.
<img  alt="Diseño sin título (4)" src="https://github.com/user-attachments/assets/74f7c1a0-9874-4030-b3ab-f8b890b330e3" />

2.
<img  alt="Diseño sin título (5)" src="https://github.com/user-attachments/assets/f68e503b-ca53-4ac2-b048-1fb92024e7d5" />

3.

<img alt="Diseño sin título (6)" src="https://github.com/user-attachments/assets/7a52e6ad-d42a-40e5-82a3-b51304edff42" />


<br></br>


**🎶 R-02.1 If the user is logged in, then the NearBeats system´s main module should provide the user with the ability to see the list of saved favorites, within 2 seconds.**

**Library Module**


1.

<img alt="Diseño sin título (7)" src="https://github.com/user-attachments/assets/9acea748-13c4-4570-ad51-aac7d3d4c328" />

2.
<img alt="Diseño sin título (8)" src="https://github.com/user-attachments/assets/2d51a741-e987-492b-9b4d-a18ba1f1c0cd" />

<br></br>

**🎶 R-01 If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to like a song, indicating appreciation for the song, within 2 seconds**


1.
<img  alt="Diseño sin título (9)" src="https://github.com/user-attachments/assets/3d5060e9-5a8e-4470-9018-a0c3c34b4a49" />
2.
<img alt="Diseño sin título (10)" src="https://github.com/user-attachments/assets/a69af657-05eb-4bdc-a1b4-c3cf893fe0ad" />



<br></br>

**🎶 R-07 If the artist is logged in then, the NearBeats system main module should provide the artist with the ability to see the music play count graph within 4 seconds.**
<img width="869" height="952" alt="image" src="https://github.com/user-attachments/assets/ace28c08-4ea9-4d9c-ab55-450117c9880e" />


**🎶 R-08 The NearBeats system could display the artist’s listener count within 3 seconds.**
1.

<img width="891" height="991" alt="image" src="https://github.com/user-attachments/assets/293db1af-7fd6-4a38-80b2-ad3fd597266a" />
2.

<img width="878" height="978" alt="image" src="https://github.com/user-attachments/assets/815a58b1-6e4d-4996-9b56-238c96a9ade0" />


## Share/Follow mockups

<img  alt="1" src="https://github.com/user-attachments/assets/7a39f1cb-926d-475d-99e4-9310bf6b6044" />
1
<img  alt="2" src="https://github.com/user-attachments/assets/fd83d38d-ba73-4c0e-9012-febbc96198e1" />
2
<img alt="3" src="https://github.com/user-attachments/assets/fdbe7458-6a8f-4c70-84f1-751ff7489fbe" />
3
<img  alt="4" src="https://github.com/user-attachments/assets/33fa156a-7763-4ed5-8933-0fbae06c1e16" />
4
<img  alt="5" src="https://github.com/user-attachments/assets/9fa78cde-175b-4449-9ea5-64a866cb28c6" />
5
<img alt="6" src="https://github.com/user-attachments/assets/9b4a8cc4-49ed-4179-a9ae-1118465ce533" />
6
<img  alt="7" src="https://github.com/user-attachments/assets/05b82b48-c3c1-4ee8-8095-f79e6e53397d" />
7
<img alt="8" src="https://github.com/user-attachments/assets/e9e17db9-bffd-4b23-aa0d-76c78d6a588d" />
8





<div align="center">

## ***3. Video***
## [Link](https://youtu.be/2bzLwYoOXts)

## ***4. Repository***
## [NearBeats repository](https://github.com/Lauraindabur/NearBeats/)

###  Ramas del Repositorio
**Rama principal (default)**: `main`  
**Ramas de trabajo actuales**:  
  - `JuanEsteban`
  - `branchlaura`
  - `danbranch`
  - `sahianbranch`

##  **5. Project management**

| 📂 Section    | 📄 Pages |
|--------------|---------|
| 🏠 Home       | [Go](Home) |
| 📌 Activities | [Go](Activities) |
| 📦 Deliverables | [Go](Deliverables) |
| 📑 Reports   | [Weeklies and sprint review](Reports) |

[Backlog](https://github.com/users/Lauraindabur/projects/3)

</div>
</details>

<details>
<summary> 🌟 Deliverable 3 </summary>

<div align="center">

# **🌟 Deliverable 3**

## ***1. Architecture & Data***


### ***1.1 Deployment Diagram***

![noiphr](https://github.com/user-attachments/assets/1f1b7ba3-5c8f-4019-9374-e2517ffbbd31)

### ***1.2 Component Diagram***
<img width="2127" height="773" alt="image" src="https://github.com/user-attachments/assets/167686ef-67de-4147-830b-0117bbb2a098" />

**Implemented Changes**

The implemented changes include the addition of methods related to R-03: If the user is logged in, then the NearBeats system could provide the user with the ability to create a playlist within 2 seconds. These are found in the Library component and are used to create and view playlist details ( playlist_detail , delete_playlist , create_playlist ), as well as play_song to listen to a playlist. In the Artist component, the display_notification_alert method from R13 was added so that followers are alerted of songs uploaded by new artists, in addition to view_artist_events from R5 to view events on each artist's profile page, and view_social_media to view the artist's social media profile.


### ***1.3 Data Model***
<img alt="Bases de datos modelo (3)" src="https://github.com/user-attachments/assets/41c4b6c9-ca92-4256-aab0-82b46a9538e1" />

**Implemented Changes**

One of the first changes we made was incorporating the **Playlist** and **PlaylistSong** tables. We added these to address **R-03**, which states that users should be able to create their own playlists. With this, **NearBeats** allows users to organize their music as they like and keep it all in one place. Additionally, this change is also related to **R-17**, since these entities enable users to quickly access their playlists and favorites from the main menu, making the experience much more seamless.

After that, we added the **Follow** table, which directly connects users with the artists they choose to follow. This change corresponds to **R-05**, as it allows users to view artists’ events from their profiles, and also to **R-13**, which involves sending a notification when a followed artist releases a new song or album. This relationship was key to making **NearBeats** feel more social and keeping users connected with their favorite artists.

Continuing along that line, we also included the **Notification** entity, which is responsible for storing the messages or alerts that the web app sends to users. We created it specifically to fulfill **R-13**, since we needed a way to store when a notification is sent, whether it has been delivered, and what information it contains. This allowed the  NearBeats to automatically notify users about new releases or activities from the artists they follow.

Finally, we modified the **Artist** entity to adapt it to these new relationships and allow better integration with the social and notification features of the web app.



## **2. Corporate Image**

### **Logo**
<p align="center">
<img alt="NearBeatsLogo2" src="https://github.com/user-attachments/assets/cd01e3c3-e3c9-4311-8a26-1904fa7d68d0" width="700" />
</p>

### **Slogan**

Recommending local artist and music

### **Color palette**
<p align="center">
  <img alt="NearBeats" src="https://github.com/user-attachments/assets/240ea595-dc68-4981-aafd-b06ea163d432" width="700">
</p>



### **Screenshots of the main interfaces: brand identity**

<img width="1365" height="693" alt="image" src="https://github.com/user-attachments/assets/c5553afd-d414-4fa6-87f2-4b6c84819a1c" />

<img width="1901" height="968" alt="image" src="https://github.com/user-attachments/assets/437fa2a3-6943-4b12-997e-c4458fbdfbce" />

<img width="1901" height="970" alt="image" src="https://github.com/user-attachments/assets/d099b5b0-aff0-4090-9523-7df7d384d29c" />



## **3. Repository**
## [NearBeats repository](https://github.com/Lauraindabur/NearBeats/)

### Repository Branches

**Main branch (default)**: `main`

**Current working branches**:

* `JuanEsteban`
* `branchlaura`
* `danbranch`
* `sahianbranch`


## **4. Video**

## ** https://youtu.be/Vt1BE8F58m0 **


##  **5. Project management**

| 📂 Section    | 📄 Pages |
|--------------|---------|
| 🏠 Home       | [Go](Home) |
| 📌 Activities | [Go](Activities) |
| 📦 Deliverables | [Go](Deliverables) |
| 📑 Reports   | [Weeklies and sprint review](Reports) |

[Backlog](https://github.com/users/Lauraindabur/projects/3)
</div>
<br></br>

</details>

<details>
<summary> 🌟 Deliverable 4 </summary>

<div align="center">


# **🌟 Deliverable 4**

## ***1. Project Requirements***

</div>

| Code   | Requirements | Developed(Yes/No) | Sprint |
|--------|--------------|-------------------|--------|
| R-04   | The NearBeats system’s main module shall provide the user with the ability to listen to a song within 1 second. | Yes | 1 |
| R-11   | If the user clicks the "Generate" button on the main module, then the NearBeats system shall display a random song filtered by genre, emotion, release date, or no filter, within 3 seconds. | Yes | 1 |
| R-16   | The NearBeats search bar shall provide the user with the ability to search for songs from title, artist or genre as keywords within 3 seconds. | Yes | 1 |
| R-01   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to like a song, indicating appreciation for the song, within 2 seconds. | Yes | 2 |
| R-02   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to save a song in Favorites within 2 seconds. | Yes | 2 |
| R-02.1 | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to see the list of saved favorites, within 2 seconds. |  Yes | 2 |
| R-02.2 | The NearBeats system should provide the user with the ability to see the library page with all the published songs, within 2 seconds. |  Yes | 1 |
| R-07   | If the artist is logged in then, the NearBeats system main module should provide the artist with the ability to see the music play count graph within 4 seconds. | Yes | 2 |
| R-09   | While the user is not logged in, the NearBeats main system module should provide the user with the ability to log in within 4 seconds. | Yes | 1 |
| R-14   | If the user applies a filter through the NearBeats search bar, then the recommendation engine should update the list of recommended songs based on the selected genre, release year, or emotion within 3 seconds. | Yes | 1 |
| R-18   | If the user is an artist, then the system should provide the user with the ability to upload songs if and only if the file is in mp3 Format, within 10 seconds. | Yes | 1 |
| R-19   | The NearBeats system should provide the user with the ability to create an account as an artist or listener by entering email, name, password and a role, within 10 seconds. | Yes | 1 |
| R-19.1   | If the user is logged in, then the Nearbeats system should provide the user with the ability to logout from their account, within 3 seconds. | Yes | 1 |
| R-21   | The NearBeats system should provide the user with the ability to view the list of songs of a selected artist, in their profile, within 2 seconds. | Yes | 2 |
| R-03   | If the user is logged in, then the NearBeats system could provide the user with the ability to create a playlist within 2 seconds. | Yes | 3 |
| R-03.1   | If the user is logged in, then the system could provide the user with the ability to add a song to an existing playlist within 2 seconds. | Yes | 3 |
| R-03.2 | If the user is logged in, then the system could provide the user with the ability to remove a song from a playlist within 2 seconds. | Yes | 3 |
| R-03.3 | If the user is logged in, then the system could provide the user with the ability to delete a playlist within 2 seconds. | Yes | 3 |
| R-05   | The NearBeats system’s main module could provide the user with the ability to view the artist’s events in their profile within 3 seconds. | Yes | 3 |
| R-06   | The NearBeats system could provide the user with the ability to view the artist’s social media links within 2 seconds. | Yes | 3 |
| R-08   | The NearBeats system could display the artist’s listener count within 3 seconds. | Yes | 2 |
| R-10   | If the user is logged in then, the NearBeats system could provide the user with the ability to follow an artist within 3 seconds. | Yes | 2 |
| R-12   | If the user clicks the share button on a song, then the NearBeats system could generate a public shareable link to that song without requiring the user to be logged in, within 2 seconds. | Yes | 2 |
| R-13   | If a followed artist publishes a new release, then the NearBeats notification service could alert the user within 1 hour of publication. | Yes | 3 |
| R-15   | As soon as the user clicks on a song to view its details, the system could display the release date within 1 second. | Yes | 3 |
| R-17   | If the user is logged in and on the main module, then the NearBeats system could provide direct access to the user’s Favorites and Playlists library through a navigation menu. | Yes | 3 |
| R-20   | The NearBeats system could provide artists and listeners with the ability to view the most listened-to artist ranking by genre, within 2 seconds. | Yes | 2 |
| R-22   | The NearBeats system could provide the artist and listeners with the ability to view the artist’s followers within 2 seconds. | Yes | 2 |
| R-23   | If the user clicks the share button on a playlist, then the NearBeats system could generate a private shareable link to that playlist if and only if the user is logged in, within 2 seconds. | Yes | 3 |

## ***2. System Design***

### ***2.1 Deployment Diagram***

![noiphr](https://github.com/user-attachments/assets/1f1b7ba3-5c8f-4019-9374-e2517ffbbd31)

### ***2.2 Component Diagram***
<img width="1126" height="343" alt="image" src="https://github.com/user-attachments/assets/9a8cc697-3978-4bd4-9de4-9afaa9f20133" />

### ***2.3 Data Model***
<img  alt="Bases de datos modelo (5)" src="https://github.com/user-attachments/assets/6e34a7e6-50d4-4fbe-a96d-1da4ef3f44a8" />
The module for managing events associated with artists has been added. This update allows events linked to each artist to be recorded, stored, and consulted within the database, thus expanding the functionality of the system and its relational model.


## ***3. Usability analysis***




| Comment / Observation                                                                 | Possible Improvement Action                                                    | Improvement Implementation (Yes / No) |
|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------|
| User 1: One user suggested making the website responsive for better viewing on mobile devices.             | Adapt the layout to be fully responsive using CSS media queries.              | No                                  |
| User 1: The same user mentioned that the slogan text on the home page is slightly small.        | Increase the slogan font size to improve visibility and emphasis.        | No                               |
 |User 2: A welcome tutorial could make it easier for users to explore the main features of the platform. | Add a short interactive onboarding or guided tour that introduces key functions. | No                                   |
| User 2: Users may navigate more comfortably with clearer visual structure on certain pages.    | Improve spacing and add visual hierarchy (titles, sections, spacing).          | Yes                                   |                       
| User 3: Users may benefit from a search feature to find content faster.                         | Implement a search bar with auto-suggestions and filtering options.            | Yes                                    |
| User 3: Consider including a dark mode option for user comfort.                                 | Add a toggle to switch between light and dark themes with persistent preference. | No                                 |
| User 3: Visual indicators of loading progress are missing when searching for or playing music.                                 | Add a spinner or skeleton during content loading. | No                                 |
| User 3: Improve the page titles and subtitles to make them more noticeable.                                 | Increase the size of the titles on the homepage and make the visual hierarchy between sections clearer. | Yes                                 |

## ***4. Repository***

### ***Commits:***

https://github.com/Lauraindabur/NearBeats/commits/main/

### ***README:***
https://github.com/Lauraindabur/NearBeats/blob/main/README.md


## ***5.Video***

https://youtu.be/9Qi1xxAXz4w

##  ***6. Project management***

| 📂 Section    | 📄 Pages |
|--------------|---------|
| 🏠 Home       | [Go](Home) |
| 📌 Activities | [Go](Activities) |
| 📦 Deliverables | [Go](Deliverables) |
| 📑 Reports   | [Weeklies and sprint review](Reports) |

[Backlog](https://github.com/users/Lauraindabur/projects/3)

<br></br>

</details>