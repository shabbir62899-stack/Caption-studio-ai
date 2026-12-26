# Caption Studio AI — Android project

A Kotlin + Jetpack Compose Android caption editor starter with:
- Gallery video selection and Media3 preview
- SpeechRecognizer integration for English, Hindi, Urdu and Hinglish locale choices (actual availability depends on the Android speech service and installed language packs)
- Editable caption text and start/end times
- Basic caption style controls
- SRT subtitle export
- GitHub Actions workflow to build a debug APK

## Build with GitHub Actions
1. Create a new GitHub repository.
2. Extract this ZIP on your phone.
3. Upload the **contents** of this folder (including the hidden `.github` folder) to the repository root.
4. Commit the files.
5. Open Actions → Build Caption Studio AI APK. Run the workflow if it did not start automatically.
6. Download the `CaptionStudioAI-debug-apk` artifact and extract it to find `app-debug.apk`.

## Current limitations
This version exports a separate `.srt` subtitle file. It does **not** yet burn captions permanently into the video or render a final captioned MP4. Speech recognition language support and quality depend on the phone's recognition provider; Hinglish Roman-script output and Urdu RTL shaping are not guaranteed by the platform recognizer. This is a source project, not a prebuilt or tested APK.
