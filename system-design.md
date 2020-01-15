## Data
```
 MusicItem {
   _id:int,
   title:str,
   src:{
     key:str,
     bucket:str
   }
 }

 PlaylistEntry {
  _id:int,
  title:str,
  music: MusicItem
 }

 Playlist {
  _id:int,
  title:str,
  list:[PlaylistEntry] 
 }
```

## Services

```
 MusicService {
   uploadToS3(file) {
     return {key,bucket}
   }
   add({key,bucket}) 
   modify({title})
   searchMusic(filter)
 }

 PlaylistService {
   create({title, list})
   modifyById(_id,{title,list})
   getPlaylistById(_id)
   searchPlaylist(filter)
 }
```