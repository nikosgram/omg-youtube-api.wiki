### Connect to channel:
---
The first step to use this YoutubeAPI is to connect with a Youtube channel.
```java
YoutubeAPI api = YoutubeAPI.create("Google API Key").channel("channel username");

System.out.println(api.channel().getId()); //print the channel's ID.
```

### Get latest uploaded Videos:
---
This is not the activity of the channel but the latest uploaded videos.
```java
//Get the channel's upload PlayList.
String uploads = api.channel().getContentDetails().getRelatedPlaylists().getUploads();

//Get 10 of the latest videos in uplaod PlayList.
PlaylistItemList itemList = api.getVideos(Parameter.create()
        .put(Parameters.PLAYLIST_ID, uploads) //Where 'uploads' you can write any playlist id.
        .put(Parameters.MAX_RESULTS, "10")
);

for (int j = 0; j < itemList.getItems().length; j++) {
    PlaylistItem video = itemList.getItems()[j];

    System.out.println("Title: " + video.getSnippet().getTitle()); //print the video's Title.
    System.out.println(" \\- Thumbnails: " + video.getSnippet().getThumbnails()); //print all thumbnail from the video.
}
```

### Get PlayLists
---
With this method you can get somes PlayLists of the channel or all.
```java
String channelId = api.channel().getId(); //Get the channel's id.

PlaylistList playlistList = api.getPlayLists(Parameter.create()
        .put(Parameters.CHANNEL_ID, channelId)
);

for (int i = 0; i < playlistList.getItems().length; i++) {
    Playlist playList = playlistList.getItems()[i];

    System.out.println("PlayList: " + playList.getSnippet().getTitle()); //print the PlayList's Title.
    System.out.println(" \\- Thumbnails: " + playList.getSnippet().getThumbnails()); //print all thumbnail from this playlist.
}
```
### Print all PlayLists and the total videos of them.
```java
public class Example {
    private static YoutubeAPI api;

    public static void main(String[] args) {
        if (args.length < 2) {
            System.out.println("Please type your API KEY and the channel name.");
            return;
        }

        api = YoutubeAPI.create(args[0]).channel(args[1]);

        String uploads = api.channel().getContentDetails().getRelatedPlaylists().getUploads();

        PlaylistItemList videos = api.getVideos(Parameter.create().put(Parameters.PLAYLIST_ID, uploads));
        System.out.println("Total Videos: " + videos.getPageInfo().getTotalResults());
        System.out.println("PlayLists: ");
        printPlayLists(null);
    }

    private static void printPlayLists(String pageToken) {
        Parameter entries = Parameter.create().put(Parameters.CHANNEL_ID, api.channel().getId());
        if (pageToken != null) {
            entries.put(Parameters.PAGE_TOKEN, pageToken);
        }

        PlaylistList playlistList = api.getPlayLists(entries);
        for (int i = 0; i < playlistList.getItems().length; i++) {
            Playlist item = playlistList.getItems()[i];

            PlaylistItemList itemList = api.getVideos(Parameter.create()
                    .put(Parameters.PLAYLIST_ID, item.getId())
                    .put(Parameters.MAX_RESULTS, "10")
            );

            for (int j = 0; j < itemList.getItems().length; j++) {
                PlaylistItem video = itemList.getItems()[j];

                System.out.println("Title: " + video.getSnippet().getTitle());
                System.out.println(" \\- Thumbnails: " + video.getSnippet().getThumbnails());
            }

            System.out.println(item.getSnippet().getTitle() + " [Videos: " + itemList.getPageInfo().getTotalResults() + ']');
        }

        if (playlistList.getNextPageToken() != null) {
            printPlayLists(playlistList.getNextPageToken());
        }
    }
}
```