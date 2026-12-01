---
title: 'Moving Away From Plex'
date: '2026-12-01T11:35:24+01:00'
draft: true
tags: [developing with grok, homelab]
categories: []
---

I have been a long term Plex user and years ago I purchased their Lifetime license to support the development of the product.
This was just before they started with the long run of weird anti consumer decisions that they made in the past couple of years.
For me the most bizarre ones were those invading users' privacy. Remember when they leaked what you've been watching to your friends and family.
Followed by adding social functionality no one asked for. Yet at the same time completely ignoring features requested by the community
for quite a while that should be considered essential features for the product. So last weekend I sat down and asked myself...

## Do I really need Plex?

Looking at the feature list directly from Plex I asked myself whether I even use such a feature:
- **Casting (Chromecast, Airplay, etc.)** - {{< fg red >}}NO{{< /fg >}}, I either use the app or the browser on the TV or connect with HDMI.
- **Live TV & DVR** - {{< fg red >}}NO{{< /fg >}}
- **Content matching** - {{< fg green >}}YES{{< /fg >}}, it's done by Plex but not really needed for me. My library is organized in a way that it wouldn't be necessary.
- **Media optimizer** - {{< fg green >}}YES{{< /fg >}}, I do just-in-time conversions for streaming but I don't keep alternate versions around. Not with the price per TB in this economy.
- **Downloads** - {{< fg red >}}NO{{< /fg >}}, on-the-go I listen to music on my DAP and if I want to access my content I can stream it.
- **Music (Content matching)** - {{< fg red >}}NO{{< /fg >}}, actually it gave me a headache in several instances when it didn't work or it
  even updated my ID3 tags to something else and against my rules that I use.
- **Music (Playback)** - {{< fg green >}}YES{{< /fg >}}, Plexamp is quite a good app for music, once you manage to get the library metadata under control.
  I use it almost exclusively with carplay but I still have issues sometimes that it can't connect even though the server is accessible.
- **Plex Home** - {{< fg yellow >}}Partially{{< /fg >}}, I have a guest profile set up for the TV in the guest room with limited access rights. 
- **Remote access** - {{< fg red >}}NO{{< /fg >}}, I do have remote access but not through their solution.
- **Multipart media** - {{< fg green >}}YES{{< /fg >}} but this doesn't work with all library types. Why?
- **Watch together** - {{< fg red >}}NO{{< /fg >}}
- **Watchlist** - {{< fg red >}}NO{{< /fg >}}
- **Credits** - {{< fg red >}}NO{{< /fg >}}
- **Skip intro/outro** - {{< fg green >}}YES{{< /fg >}}
- **Search** - {{< fg red >}}NO{{< /fg >}}, not that I wouldn't like to search but it's as bad as Microsoft's start menu search.
- **Play queue** - {{< fg green >}}YES{{< /fg >}}
- **Recommended & Related** - {{< fg red >}}NO{{< /fg >}}
- **Extras & Trailers** - {{< fg red >}}NO{{< /fg >}}
- **Notifications** - {{< fg red >}}NO{{< /fg >}}
- **Webhooks** - {{< fg red >}}NO{{< /fg >}}

I get that there are users for whom these features are essential but for me there wasn't any useful addition in quite some time.

## Where do I go next?

One of the options would be to do what so many people do nowadays. Switch to Jellyfin. But would that really help me?
My use case is quite limited to just a short list of features and I don't need all of the burden. My library is already
organized in a certain way and in the end I'm again at the mercy of Jellyfin developers to rely on features.

So I built a list of "must have"s and "nice to have"s and their feasibility.

### Must haves
- **Collections** - a different place for Movies, Series, Home Video, etc.
- **Search** - fast, fuzzy finder like behavior
- **Profiles** - limit access to certain collections
- **Multipart playback**
- **Just in time conversions**
- **Play queues**

### Nice to have
- **Skip intro/outro**

### Not in scope
- Music - I'm keeping Plex and Plexamp around for this and carplay. Still not sure what next. Especially as I plan to
  move back to Android, and with SD card support, I might not need any streaming at all then.

## Grok Build to answer
So I thought about the big picture of how the system should behave and gave it to Grok Build to handle. I don't have the full
prompt around, but it was something like this:

> Hey, I want to build a simple LAN media streaming server. Backend in node running on Apple M1 chip reading media mounted to /Volumes.
Single json configuration, storage at your recommendation (sqlite, json, ...) you pick. Frontend web page for browsing and playback.
Search running through websocket handled by fzf on the backend. Media divided into Collections (movies, series, home video). Each
collection has 0-N access PINs. No PIN means full access, with PINs only after entering one of the PINs is the collection accessible.
Media are organized in folders and this structure should be kept in the frontend. (e.g. Series Name/Season 01/S01E10 - episode name.mp4).
Non-mp4 media files need to be converted on the fly with ffmpeg. There are also multipart media with suffix .partN.ext that should
behave as a single file on the frontend. Each folder view on frontend has "Shuffle" and "Play all" buttons that will play all media in the folder
and subfolders in order or shuffled. Folders order before files. Player has "Next" and "Previous" to navigate queue, autoplay toggle.
The queue can be only in memory and does not need to be kept on reloads. Please, ask me any questions and prepare docs and your work tasks.

It did ask me a few questions and then it cost me about 4 hours of code reviews in total and about 70% of my weekly tokens from the lowest paid tier
to complete it.

There were a few glitches that I had to fix, e.g. overflowing text in tiles, but nothing major and it's been working flawlessly since.
The just-in-time conversion runs much smoother than the Plex version. Grok added HW decode/encode support which I guess Plex wasn't utilizing.
Furthermore, the multipart media works in every collection not just for certain types like in Plex. Finally, we added support for `launchd` and
it now autostarts as well.


## Final thoughts

The thing I enjoy the most is the Search. Being able to just type "sg1200" and hit Enter to play the exact episode of a series I want can't be beaten.
In the near future I was thinking about adding optional downscaling for remote streaming. But having the solution as simple as I need it to be
and matching all my needs seems like the best option to have full control over it. Thanks Grok.
