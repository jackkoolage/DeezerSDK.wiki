## DeezerSDK

`Download:`[https://github.com/jackkoolage/DeezerSDK/releases](https://github.com/jackkoolage/DeezerSDK/releases)<br>
`NuGet:`
[![NuGet](https://img.shields.io/nuget/v/DeQmaTech.DeezerSDK.svg?style=flat-square&logo=nuget)](https://www.nuget.org/packages/DeQmaTech.DeezerSDK)<br>


# Features:
* Assemblies for .NET 4.5.2 and .NET Standard 2.0 and .NET Core 2.1
* Just one external reference (Newtonsoft.Json)
* Easy installation using NuGet
* Upload/Download tracking support
* Proxy Support
* Upload/Download cancellation support


# List of functions:
**Token**
1. GetAccessToken
1. GetVerificationCode
1. ExchangingVerificationCodeForAToken
1. Register

**AccountClient**
1. UserInfo
1. UserOptions
1. ApplicationGrantedPermissions
1. GetCFtoken

**Albums**
1. List
1. ListRecursively
1. Metadata
1. Rate
1. Comments
1. CommentsRecursively

**Artists**
1. ListRecursively
1. List
1. Metadata
1. Albums
1. AlbumsRecursively
1. Comments
1. CommentsRecursively
1. Playlists
1. PlaylistsRecursively
1. Fans
1. FansRecursively
1. Top5Tracks
1. RelatedArtists
1. RelatedArtistsRecursively
1. MixesTracks

**Comments**
1. PlaylistComments
1. PlaylistCommentsRecursively
1. AlbumCommentsRecursively
1. AlbumComments
1. ArtistComments
1. ArtistCommentsRecursively
1. WritePlaylistComment
1. WriteArtistComment
1. WriteAlbumComment
1. Delete
1. Metadata

**Favorites**
1. RemovePlaylist
1. AddPlaylist
1. AddPodcast
1. RemovePodcast
1. AddRadio
1. RemoveRadio
1. AddAlbum
1. RemoveAlbum
1. AddArtist
1. RemoveArtist
1. AddTrack
1. RemoveTrack

**Folders**
1. Metadata
1. List
1. ListRecursively
1. Create
1. AddPlaylist
1. RemovePlaylist
1. AddAlbum
1. RemoveAlbum
1. Items

**Genres**
1. AllGenres
1. Artists
1. Radios
1. Metadata

**History**
1. RecentlyPlayedTracks
1. RecentlyPlayedTracksRecursively

**Mine**
1. RecommendedAlbums
1. RecommendedPlaylists
1. RecommendedArtists
1. RecommendedTracks
1. UploadMP3
1. SetAvatarPicture
1. UnFollow
1. Follow
1. Followers
1. FollowersRecursively
1. Followings
1. FollowingsRecursively
1. IsFollowingMe
1. MyMP3s
1. MyMP3sRecursively
1. ListFlowTracks

**Playlists**
1. List
1. ListRecursively
1. Add
1. AddMultiple
1. Remove
1. RemoveMultiple
1. Metadata
1. Exists
1. Create
1. Edit
1. Delete
1. Clear
1. Rate
1. OrderInPlaylist
1. SetArtwork
1. MarkAsSeen
1. Tracks
1. RecommendationTracks
1. Fans
1. TrackExists
1. Search

**Radios**
1. Tracks
1. List2
1. List3
1. Genres
1. Metadata
1. Top25Radios
1. List
1. ListRecursively

**Search**
1. Playlists
1. Tracks
1. Artists
1. Albums
1. Historys
1. Radios
1. Users
1. AdvancedTracksSearch
1. AutocompleteSearch

**StaffPicks**
1. AlbumsOfTheWeek
1. TopTrackAlbumArtistPlaylist
1. NewAlbumsInCountry
1. NewAlbumsInCountryRecursively

**Tracks**
1. List
1. ListRecursively
1. Delete
1. Metadata
1. Exists
1. GenerateDirectLink

**Users**
1. Metadata
1. Albums
1. AlbumsRecursively
1. Artists
1. ArtistsRecursively
1. Playlists
1. PlaylistsRecursively
1. Followings
1. FollowingsRecursively
1. Followers
1. FollowersRecursively
1. Tracks
1. TracksRecursively
1. Radios
1. RadiosRecursively
1. TopAlbums
1. TopPlaylists
1. TopArtists
1. TopTracks
1. ListFlowTracks
1. PushNotification