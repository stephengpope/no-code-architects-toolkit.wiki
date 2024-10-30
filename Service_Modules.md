# Service Modules

The No-Code Architects Toolkit is structured around service modules, each designed to handle specific functionalities. This modular approach allows for flexible customization and easy maintenance. Below is an overview of each service module and its role in the toolkit.

---

## GCP Toolkit

The GCP Toolkit handles file uploads to Google Cloud Storage and manages interactions with Google services.

- **Purpose**: Upload media files to Google Cloud Storage (GCS) buckets, enabling cloud storage and retrieval.
- **Core Functions**:
  - **Upload to GCS**: Uploads a file to a specified GCS bucket.
  - **Error Handling**: Logs any issues encountered during the upload process, including authentication errors and bucket access issues.
- **Environment Variables**:
  - `GCP_SA_CREDENTIALS`: Path to the GCP service account JSON file.
  - `GCP_BUCKET_NAME`: Name of the GCS bucket where files will be stored.

This module uses the Google Cloud Storage API and relies on the service account for authentication. Ensure your GCP service account has sufficient permissions to access the bucket.

---

## S3 Toolkit

The S3 Toolkit provides integration with S3-compatible storage, such as DigitalOcean Spaces, for media file uploads.

- **Purpose**: Manage media storage on S3-compatible platforms by uploading files and retrieving URLs.
- **Core Functions**:
  - **Upload to S3**: Uploads a file to an S3 bucket or Space.
  - **Error Logging**: Captures and logs errors, such as missing access credentials or failed upload attempts.
- **Environment Variables**:
  - `S3_ENDPOINT_URL`: The endpoint for the S3-compatible storage service (e.g., DigitalOcean Spaces).
  - `S3_ACCESS_KEY`: Access key for the S3-compatible service.
  - `S3_SECRET_KEY`: Secret key for the S3-compatible service.
  - `S3_BUCKET_NAME`: The name of the bucket or Space.

This module is compatible with AWS S3 and any service that supports the S3 API. It authenticates using access keys and connects to the storage endpoint specified in the configuration.

---

## Transcription Service

The Transcription Service uses AI-driven tools to transcribe audio and video files, offering multiple formats for transcription output.

- **Purpose**: Generate text transcriptions and captions (SRT/VTT) from audio or video files.
- **Core Functions**:
  - **Generate Transcription**: Processes audio or video files to generate transcripts.
  - **Timestamp Support**: Includes timestamps for each word if requested, useful for creating synchronized captions.
  - **Error Handling**: Manages transcription errors (e.g., file type mismatches, failed API requests).
- **Supported Formats**:
  - Plain text (`.txt`)
  - SubRip Subtitle (`.srt`)
  - Web Video Text Tracks (`.vtt`)

This module is powered by AI-based transcription models (e.g., OpenAI’s Whisper) and is designed to work with webhook notifications for asynchronous processing.

---

## FFmpeg Toolkit

The FFmpeg Toolkit leverages the FFmpeg library to perform a variety of media manipulation tasks, including file conversion and video processing.

- **Purpose**: Handle media file transformations, such as audio extraction, video combination, and captioning.
- **Core Functions**:
  - **Convert Media to MP3**: Converts a media file to MP3 with configurable bitrate.
  - **Combine Videos**: Merges multiple video files into one.
  - **Caption Video**: Embeds captions into a video using an SRT file.
  - **Extract Keyframes**: Captures keyframes from video files at specified intervals.
- **Error Handling**: Captures FFmpeg errors, such as unsupported file formats or incorrect command syntax.

Ensure FFmpeg is installed and accessible in your system path. The toolkit relies on FFmpeg’s extensive media processing capabilities for all video and audio manipulations.

---

## Webhook Service

The Webhook Service allows external applications to receive real-time notifications about the status of processing tasks.

- **Purpose**: Notify clients of job completion or error statuses for media processing tasks.
- **Core Functions**:
  - **Send Webhook Notification**: Posts data to a specified URL when a task completes, fails, or reaches an important status update.
  - **Retry Mechanism**: Attempts to resend notifications if a failure occurs due to network issues.
- **Usage**: Pass the `webhook_url` parameter to an endpoint to receive updates on that URL.
- **Error Handling**: Logs webhook failures and includes a retry mechanism to improve reliability.

This service allows seamless integration with other platforms by informing them of task statuses, ideal for asynchronous processing scenarios.

---

These service modules form the backbone of the toolkit, each with a focused responsibility that contributes to the toolkit’s overall functionality and extensibility. Understanding these modules enables more efficient customization, troubleshooting, and scaling of the toolkit’s capabilities.
