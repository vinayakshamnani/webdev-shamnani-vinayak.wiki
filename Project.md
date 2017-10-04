# Problem Statement 

While we already have portals where users can view/comment on movies, songs, image etc., there needs to be a portal that does all of these at the same place. This project presents an attempt at that.

# Description/Solution

The portal will be a kind of a social network where users can browse movies, music and images from the web at the same site. We plan to utilize the Internet Movie Database (IMDb), Soundcloud and Flickr APIs for each category of media on our page. The users can either register or login to the portal using one of their existing social networks (Facebook, Twitter etc.)
We also plan on integrating their existing flickr and soundcloud accounts, if they have one and wish to connect that with our portal. Finally, we attempt to populate the user’s page with media based on their browsing/comment history and critics’ comments.

### Domain Objects

1.	Digital media (Image/Movie/Song)
2.	Artist (Singer/Actors)
3.	Genre
4.	User-defined collection of media

### Human Users

1.	Anonymous/Guest Users
Browse through popular media on the website (General, not based on interests/profile)
Search capability
Listen to/view media
2.	Registered User (General)
Have a profile (public or private)
All the capabilities of anonymous/guest users
Store a song/movie in collection
Like/dislike reviews
Search through their own private collection of media
3.	Registered Critic
Have a profile
All the capabilities of anonymous/guest users
Leave a critique on media/collection
4.	Admin
Monitor the website.
Attend to user reports.

### Relationships between human users

1.	Guest user
Can view public profiles of critics and registered users. 
Can check who has liked/critiqued on a media
2.	Registered User
Add another user as a friend
Send message to another user/critic
Follow a critic/user
3.	Registered Critic
Send message to user/critic
Follow another critic

### Relationships between human users and domain objects

1.	Guest User
Browse/watch/listen to media
Report media
2.	Registered User
Browse/watch/listen to media
Favorite/Like media
Follow an artist
Create a collection
Search by Artist etc.
Report media
3.	Registered critic
Add a critique to media/collection
Follow an artist

### Relationships between domains

1.	Media
Can have multiple artists
Can belong to a genre or more
Can belong to a user collection
2.	Artist
Can have one or more media
Can have media under multiple genre
3.	Genre
Can have one or more artists
Can have one or more media

4.	Media collection
Can have one or more media
Can have on or more genre

