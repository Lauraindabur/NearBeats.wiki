
<div align="center">

# **👥 Team members**


**Daniela Salazar Amaya**  
_Scrum master_

**Laura Indabur García**  
_Developer_

**Sahian Salomé Gutiérrez Ossa**  
_Developer_

**Juan Esteban Orrego Gomez**  
_Developer_

<br><br>


# **🧭Product Vision Board**

![Vision Board- Team 2 (1)](https://github.com/user-attachments/assets/7ca79e48-5829-4a78-b4a8-d2d284976b48)
**Link:**
https://miro.com/welcomeonboard/UWhxY2VtSHFDK0JNeGIyZkJabTBZL0pLR2Z6a2hEVjhsN2NCQUdTcFhDQ0lRblNQdEkwTkhhYWNodW0rTTA5ekZMaWhuU01qRjIzQTRYSGZFeWxjbGNCNkNmdmkwdlkvZ2habVhnV3R1T1JpSEY1djFuaC9pYnNWV0pDYmhRYnpBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=137430110175

<br><br>
</div>

# **📜Information that validates the problem**

 → Rekabsaz, N., Kucherbaev, P., & Jannach, D. (2023). Popularity Degradation Bias in Local Music Recommendation. arXiv. https://arxiv.org/abs/2309.11671

 → Worldwide Independent Network (WIN). (2023). Independent labels drive artists’ digital success according to Latin American Independent Music Observatory report. https://winformusic.org/independent-labels-drive-artists-digital-success-according-to-latin-american-independent-music-observatory-report/
 → Tinati, R., & MacNeill, C. (2021). What is fair? Exploring artists’ perspectives on algorithmic fairness in music platforms. arXiv. https://arxiv.org/abs/2106.02415

 → Digimillennials. (2025, July 7). If we don’t build our own platforms, we’ll keep drowning in foreign algorithm. https://digimillennials.com/music/if-we-dont-build-our-own-platforms-well-keep-drowning-in-foreign-algorithm/

 → UK Intellectual Property Office. (2023). The impact of algorithmically driven recommendation systems on music consumption and production: A literature review. GOV.UK. https://www.gov.uk/government/publications/research-into-the-impact-of-streaming-services-algorithms-on-music-consumption/the-impact-of-algorithmically-driven-recommendation-systems-on-music-consumption-and-production-a-literature-review

 → Arriagada, A., Lavín, M., Martínez, A., & Olivares, D. (2025). “Cantando para el algoritmo”: Spotify y su impacto en la producción, distribución y monetización de la música en Chile. Universidad Adolfo Ibáñez. https://culturasocialmedia.uai.cl/

 → Flórez Román, D. (2022). Las plataformas digitales y su función en los nuevos artistas urbanos. Repositorio UNIMINUTO. https://repository.uniminuto.edu/items/553f65f2-ef47-4adb-a3c9-edf1b49233e5

 → Universidad Externado de Colombia. (2022). Los artistas colombianos y las plataformas de música digitales. https://bdigital.uexternado.edu.co/entities/publication/7fd29d4f-d9fa-4e33-8e5a-ddcb5002b2bc

<br><br>

# **📌Requirements priorization MoSCoW**

1. To like a song (S)

2. To save a song to Favorites(S) 

3. To create playlists (C)

4. To listen to music (M)

5. To view the artist's events (C)

6. To view the artist's social media links (C)

7. To view the artist's play count graph (S)

8. To view the artist's monthly listener count (C)

9. To log in (S)

10. To follow an artist (C)

11. To recommend a random song (M)

12. To share songs (C)

13. To notify about new releases from followed artists (C)

14. To filter recommendations by genre, release year, or emotion (S)

15. To view a song’s release date (C)

16. To search songs (M)

17. To access the Favorites and playlists library (C)

18. To upload songs (S)

19. To register as an artist or listener (S)

20. To view the most listened-to artist ranking by genre (C)

21. To view the artist's songs (S)

22. To view the artist's followers (C)

23. To share playlists (C)

<br><br>

# **✅Requirements Specification**



| Type     | Code | Requisito |
|----------|--------|-----------|
| Shall    | R-04   | The NearBeats system’s main module shall provide the user with the ability to listen to a song within 1 second. |
| Shall    | R-11   | If the user clicks the "Generate" button on the main module, then the NearBeats system shall display a random song filtered by genre, emotion, release date, or no filter, within 3 seconds. |
| Shall    | R-16   | The NearBeats search bar shall allow the user to search for songs using title, artist, or genre as keywords, within 3 seconds. |
| Should   | R-01   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to like a song, indicating appreciation for the song, within 2 seconds. |
| Should   | R-02   | If the user is logged in, then the NearBeats system’s main module should provide the user with the ability to save a song in Favorites within 2 seconds. |
| Should   | R-07   | If the artist is logged in then, the NearBeats system main module should provide the artist with the ability to see the music play count graph within 4 seconds. |
| Should   | R-09   | While the user is not logged in, the NearBeats main system module should provide the user with the option to log in within 4 seconds. |
| Should   | R-14   | If the user applies a filter through the NearBeats search bar, then the recommendation engine should update the list of recommended songs based on the selected genre, release year, or emotion within 3 seconds. |
| Should   | R-18   | If the user is an artist, then the system should provide the user with the ability to upload songs if and only if the file is in mp3 Format, within 10 seconds. |
| Should   | R-19   | The NearBeats system should provide the user with the ability to create an account as an artist or listener by entering email, name, password and a role, within 10 seconds. |
| Should   | R-21   | The NearBeats system should provide the user with the ability to view the list of songs of a selected artist, in their profile, within 2 seconds. |
| Could    | R-03   | If the user is logged in, then the NearBeats system could provide the user with the ability to create a playlist within 2 seconds. |
| Could    | R-05   | The NearBeats system’s main module could provide the user with the ability to view the artist’s events in their profile within 3 seconds. |
| Could    | R-06   | The NearBeats system could provide the user with the ability to view the artist’s social media links within 2 seconds. |
| Could    | R-08   | The NearBeats system could display the artist’s listener count within 3 seconds. |
| Could    | R-10   | If the user is logged in then, the NearBeats system could provide the user with the ability to follow an artist within 3 seconds. |
| Could    | R-12   | If the user clicks the share button on a song, then the NearBeats system could generate a public shareable link to that song without requiring the user to be logged in, within 2 seconds. |
| Could    | R-13   | If a followed artist publishes a new release, then the NearBeats notification service could alert the user within 1 hour of publication. |
| Could    | R-15   | As soon as the user clicks on a song to view its details, the system could display the release date within 1 second. |
| Could    | R-17   | If the user is logged in and on the main module, then the NearBeats system could provide direct access to the user’s Favorites and Playlists library through a navigation menu. |
| Could    | R-20   | The NearBeats system could provide artists and listeners with the ability to view the most listened-to artist ranking by genre, within 2 seconds. |
| Could    | R-22   | The NearBeats system could provide the artist and listeners with the ability to view the artist’s followers within 2 seconds. |
| Could    | R-23   | If the user clicks the share button on a playlist, then the NearBeats system could generate a private shareable link to that playlist if and only if the user is logged in, within 2 seconds. |



| Sprint   | Requisitos asignados                            |
|----------|--------------------------------------------------|
| Sprint 1 | R-04 <br> R-11 <br> R-16 <br> R-19 <br> R-09    <br>R-14  <br>R-18                      |





