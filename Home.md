API:

/api/torrents

GET:

liste over torrents i kø

POST: {"link":"_torrentlink_"}

tilføj torrent til kø

PUT: 

Hvis der er links i kø: 200 - {"link":"_torrentlink_"}

Hvis køen er tom: 410