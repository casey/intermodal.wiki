### Chaumian Ratio Tracker

Many torrent indices implement a ratio tracking system, to encourage seeding. It would be nice to implement this with a Chaumian bank style setup, such that the index hands out upload credits, but cannot link upload credits to particular users. This idea is very half-baked. [Danake](https://lightweight.money) looks like it might be a good fit for the credit system.

### Personal Torrent Index

It would be nice to allow users to run a torrent index that is completely private to them, allowing them to share their own content between devices. This could be done by allowing them to self-host the index, but the public instance could also allow users to register private or encrypted torrents for personal use only.

### Add-on-announce

When users create an intermodal torrent and add an intermodal tracker announce URL, the tracker should report an interested peer when they first announce the torrent. This peer would be the the tracker itself, which should connect to the user's peer, download the intermodal manifest, and parse it and add it to the torrent index. This would allow users to add torrents to the index without doing anything more than adding it to their client. This would be especially useful if you wanted to add a torrent to a large number of indices a the same time.