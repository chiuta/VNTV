# Notice

**Code:** Apache-2.0 licence (see each component). **Font:** Oswald, SIL Open Font License 1.1 (`src/fonts/OFL-Oswald.txt`).

**Content:** VNTV hosts no video. It plays trailers that VideoNeat.com hosts on TROM's PeerTube instance
(videos.trom.tf), and videos from PeerTube channels the viewer chooses. Trailers remain the property of their
producers (PBS, BBC and others) and are shown for discovery, with a link to the official source. VNTV never shows or
links torrent/magnet files.

**No storage or redistribution by VNTV:** the trailers are streamed from the host named above, not copied by VNTV; the app (service worker, browser cache) stores only its own files and the catalogue metadata (titles, links), never video files. The app does not embed PBS or BBC sites: the copies are held by the PeerTube host (see the status clarification below).

**Takedown and problems:** if you own content shown in VNTV and want it removed, contact TROM
(https://www.tromsite.com/contact/) — removing it from VideoNeat or videos.trom.tf removes it from VNTV automatically.

**Privacy:** no accounts, no analytics, no cookies, and by default no requests except to TROM's own hosts (www.videoneat.com and videos.trom.tf); other hosts are contacted only if the viewer adds a PeerTube channel, enters a LibreTranslate address or explicitly picks MyMemory. In P2P mode your IP address
is visible to the other viewers you exchange video data with; the app says so before you use it and offers direct
playback instead. Settings, favorites and translations stay in your browser.

**Status clarification (2026-10-27):** this repository does not document any permission from the trailer producers or from TROM/VideoNeat for showing the trailers in VNTV, nor any endorsement of VNTV by them: to be clarified by the author. The relation to VideoNeat is described in README.md.
