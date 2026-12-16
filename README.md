# SONI Video Downloader + Auto-Reposter

The Auto-Reposter adds a manual review and publishing flow to the existing Flask/yt-dlp downloader.

## Workflow

1. Paste a supported video URL and download it.
2. SONI extracts the source description/caption from the downloader metadata.
3. Choose **Use Original** or generate an alternate caption with OpenAI.
4. Edit the final post text (X allows up to 280 characters in this implementation).
5. Confirm that you own the video or have permission to repost it.
6. Publish the downloaded video and caption to X. SONI returns the published post URL.

Publishing is never automatic.

## Environment variables

Set these in the Render service's Environment page:

- `X_API_KEY`: X developer app consumer/API key
- `X_API_SECRET`: X developer app consumer/API secret
- `X_ACCESS_TOKEN`: user access token for the X account that will publish
- `X_ACCESS_TOKEN_SECRET`: user access token secret
- `OPENAI_API_KEY`: optional; enables AI caption rewriting
- `OPENAI_MODEL`: optional; defaults to `gpt-4.1-mini`

The X app must have user-context OAuth 1.0a read/write permissions and the account/app must have API access that permits media upload and posting. Generate the access token pair for the intended X account after setting the app permissions. If permissions are changed later, regenerate the access token pair.

Do not commit real keys or tokens. Use Render environment variables, not source code.

## Notes and limitations

- Caption extraction depends on metadata exposed by the source platform; some posts provide no description or only partial text.
- AI rewriting requires a separately configured OpenAI API key and may incur API charges.
- X publishing requires X developer API access and may incur platform charges or be subject to account/API limits.
- The current implementation uses X's OAuth 1.0a user credentials through Tweepy and the X media upload/status endpoints.
- The app only publishes a downloaded job that exists in the current running server process. A server restart clears in-memory download job state.
- Only repost content you own or are authorized to redistribute, and comply with each source platform's terms.
