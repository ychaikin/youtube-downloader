# Run the downloader locally on the Mac

One command starts a Node.js server on localhost that serves the Angular and TypeScript interface and runs yt-dlp and FFmpeg on the Mac. Start with the latest stable Angular release. GitHub Pages could serve the interface, but running those tools would still require a separate service. The user operates the downloader and can share the finished files.

The server accepts individual video links, including several submitted together. A video link that includes a playlist ID selects only that video. The server uses the MP4 preset and offers each file to the browser with the video title as its suggested filename so the browser controls where to save it.

The downloader runs without YouTube account credentials and tells the user when a video requires sign-in.

The server processes one video at a time. The page shows progress for the active transfer, including a percentage when available, and identifies the final MP4 preparation step. As each MP4 becomes ready, the page starts its browser download automatically. If a video fails, the page shows the reason beside that link and the server continues with the queue. The user can retry the failed link on its own.

Closing the tab leaves the server working through the queue. Reopening the page while the server is running shows current progress and a **Save MP4** button for each video that finished while the tab was closed.

The user can cancel a waiting or active download. Canceling the active video stops work on it and lets the next video start. The remaining videos keep their order.

Each server session starts with an empty queue. Finished MP4s stay available through **Save MP4** for the rest of the session. When the server quits, it removes its temporary files. The user keeps any files saved through the browser and can submit unfinished links again after a restart.
