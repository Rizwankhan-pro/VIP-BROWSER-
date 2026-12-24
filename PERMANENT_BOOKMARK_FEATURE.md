# Permanent Bookmark Feature

- A blue floating `CONTINUE BOOKMARK 🚀` button is overlaid near the top of the browser page.
- Tapping it opens the saved permanent bookmark.
- Long-pressing it asks for a password before opening the editor for the bookmark name and URL.
- The edit password is checked using a SHA-256 hash and is not stored as plain text in the source.
- The bookmark defaults to Google on a fresh install.
- The name and URL are stored in Android SharedPreferences and remain saved across app restarts and app updates.
- The permanent bookmark is also shown at the top of the Bookmarks screen.

Password note: The password gate is an app-level deterrent, not strong security; a person who reverse-engineers the APK can potentially bypass it.

Build note: This source modification was not compiled into an APK in this environment because the Android Gradle build tool/SDK is not available here.
