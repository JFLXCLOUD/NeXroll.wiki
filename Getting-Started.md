# Getting Started

This guide will help you get NeXroll up and running after installation.

## Accessing NeXroll

After installation:

1. Open NeXroll from the Start Menu or desktop shortcut
2. Open your web browser and navigate to **http://localhost:9393**

## First-Time Setup

### 1. Connect to Your Media Server

NeXroll supports both Plex and Jellyfin. You can only connect to one server at a time.

#### Connecting to Plex

- Navigate to the **Connect** page
- Choose **Plex** as the server type
- Select one of the connection methods:

  **Method 1: URL and Token**
  - Enter your Plex server URL (e.g., `http://192.168.1.100:32400`)
  - Enter your Plex token (get this from Plex Web → Settings → General → Advanced → Authentication Token)

  **Method 2: Stable Token (Recommended)**
  - Click "Get Stable Token"
  - This runs `setup_plex_token.exe` which provides a persistent token
  - The token will work across different machines and networks

- Click **Connect**

#### Connecting to Jellyfin

- Navigate to the **Connect** page
- Choose **Jellyfin** as the server type
- Enter your Jellyfin server URL (e.g., `http://192.168.1.100:8096`)
- Enter your Jellyfin API key (found in Jellyfin Dashboard → Advanced → API Keys)
- Click **Connect**

### 2. Upload Your First Preroll

1. Go to the **Prerolls** page
2. Click **Upload Prerolls**
3. Select one or more video files
4. Fill in metadata:
   - **Title**: Name of the preroll
   - **Description**: Optional description
   - **Tags**: Keywords for organization
   - **Primary Category**: Choose or create a category
5. Click **Upload**

**Note**: FFmpeg must be installed for automatic thumbnail generation. If thumbnails don't appear, install FFmpeg via the installer or manually.

### 3. Create Categories

Categories help organize your prerolls:

1. Go to the **Categories** page
2. Click **Create Category**
3. Enter a name (e.g., "Default", "Halloween", "Christmas")
4. Optionally set date ranges for seasonal categories
5. Click **Create**

**Holiday Presets**: Use the "Initialize Holiday Presets" button to quickly create common holiday categories with appropriate date ranges.

### 4. Apply a Category to Plex

1. Go to the **Categories** page
2. Find your category
3. Click **Apply to Plex**
4. NeXroll will set this category as the preroll sequence in Plex

For Jellyfin, categories are applied differently - they create playlists that can be set as prerolls.

### 5. Set Up Scheduling (Optional)

For automated preroll rotation:

1. Go to the **Schedules** page
2. Click **Create Schedule**
3. Configure:
   - **Name**: Schedule name
   - **Category**: Which category to use
   - **Date/Time Range**: When this schedule is active
   - **Recurrence**: Daily, weekly, etc.
4. Set a **Fallback Category** for when no schedule is active
5. Click **Create**

## Basic Usage

### Managing Prerolls

- **View**: Switch between Grid and List views
- **Edit**: Click the edit button on a preroll to modify metadata
- **Delete**: Remove prerolls you no longer need
- **Bulk Operations**: Select multiple prerolls for batch category changes

### Monitoring

- **Dashboard**: Overview of your library, storage usage, and active schedules
- **Logs**: Check `%ProgramData%\NeXroll\logs` for detailed logs
- **Scheduler Status**: Real-time status of active schedules

## Next Steps

- Explore [[Configuration]] for advanced settings
- Learn about [[System Tray]] and [[Windows Service]] for background operation
- Check out [[Docker]] if you prefer containerized deployment
- Refer to [[API Documentation]] for programmatic access

## Troubleshooting

If you encounter issues:

- Ensure your media server is running and accessible
- Verify network connectivity between NeXroll and your server
- Check the logs in `%ProgramData%\NeXroll\logs`
- See [[Troubleshooting]] for common issues and solutions