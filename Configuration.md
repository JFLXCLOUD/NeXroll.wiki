# Configuration

This page covers advanced configuration options in NeXroll, including settings, path mappings, and external folder mapping.

## Accessing Settings

Access the Settings page from the top navigation bar in the NeXroll web UI.

## General Settings

### Preroll Storage

- **Storage Path**: The directory where NeXroll stores uploaded preroll videos
- **Storage Usage**: Monitor disk usage of your preroll library
- This is set during installation but can be changed if needed

### UI Preferences

- **Items per page**: Control pagination (default 20, max 50)
- **View mode**: Grid or List view preferences

## Path Mappings (Plex)

Path mappings translate local/UNC paths to Plex-compatible paths. This is crucial when NeXroll and Plex run on different machines or in containers.

### UNC/Local → Plex Path Mappings

Define prefix pairs to translate paths:

1. Go to **Settings** → **UNC/Local → Plex Path Mappings**
2. Click **Add Mapping**
3. Enter:
   - **Source Prefix**: The path as seen by NeXroll (e.g., `\\NAS\PreRolls` or `/data/prerolls`)
   - **Destination Prefix**: The path as seen by Plex (e.g., `Z:\PreRolls` or `/mnt/nas/PreRolls`)

**Examples:**

| Scenario | Source Prefix | Destination Prefix |
|----------|---------------|-------------------|
| Plex on Windows (drive letter) | `\\NAS\PreRolls` | `Z:\PreRolls` |
| Plex on Linux (host networking) | `\\NAS\PreRolls` | `/mnt/nas/PreRolls` |
| Docker NeXroll → Windows Plex | `/data/prerolls` | `Z:\Prerolls` |
| Windows NeXroll → Windows Plex | `C:\Prerolls` | `C:\Prerolls` |

**Rules:**
- Longest-prefix matching wins
- On Windows, source matching is case-insensitive
- The separator (`\` or `/`) is inferred from the destination prefix
- Translation applies to both "Apply to Plex" and Scheduler operations

### Testing Translations

Use the **Test Translation** feature to validate your mappings:

1. Enter a source path
2. Click **Test Translation**
3. Verify the output matches what Plex expects

## External Folder Mapping

Index existing preroll directories without moving files.

### Map Existing Preroll Folder

1. Go to **Settings** → **Map Existing Preroll Folder**
2. Enter the folder path (local or UNC)
3. Configure options:
   - **Recursive**: Include subdirectories
   - **Extensions**: File extensions to include (e.g., `.mp4,.avi,.mkv`)
   - **Generate Thumbnails**: Create thumbnails for videos
   - **Tags**: Add tags to imported prerolls
4. Click **Dry Run** to preview what will be imported
5. Click **Apply** to create entries

**Important Notes:**
- Files are marked as `managed=false`
- This protects them from on-disk moves/deletes when editing metadata
- Changes to primary category won't affect the physical files

## Media Server Settings

### Plex Configuration

- **Server URL**: Your Plex server address
- **Authentication Token**: Plex access token
- **Stable Token**: Persistent token for cross-environment use

### Jellyfin Configuration

- **Server URL**: Your Jellyfin server address
- **API Key**: Jellyfin access key

**Note**: Only one server (Plex or Jellyfin) can be connected at a time.

## Scheduler Configuration

### Schedule Settings

- **Active Schedules**: Enable/disable individual schedules
- **Fallback Category**: Default category when no schedule is active
- **Real-time Status**: Monitor scheduler activity

### Creating Schedules

1. Go to **Schedules** page
2. Click **Create Schedule**
3. Configure:
   - Name and description
   - Associated category
   - Date/time ranges
   - Recurrence patterns (daily, weekly, monthly)
   - Priority (for overlapping schedules)

## Logging and Observability

### Log Locations

- **Service Logs**: `%ProgramData%\NeXroll\logs\service.log`
- **App Logs**: `%ProgramData%\NeXroll\logs\app.log`
- **Tray Logs**: `%ProgramData%\NeXroll\logs\tray.log`

### Log Levels

Logs include various levels of detail for troubleshooting.

## Database

- **Location**: `%ProgramData%\NeXroll\nexroll.db`
- **Backup**: Regularly backup this SQLite database
- **Migration**: Automatic schema updates on version upgrades

## Performance Tuning

### Thumbnail Generation

- Requires FFmpeg
- Configurable quality settings
- Background processing for large libraries

### API Rate Limiting

- Built-in rate limiting for API endpoints
- Configurable limits for high-traffic scenarios

## Security Considerations

- Store tokens securely
- Use HTTPS when possible
- Regular token rotation for Plex
- Firewall rules for port 9393

## Troubleshooting Configuration

- **Path mapping issues**: Use "Test Translation" to verify
- **Connection problems**: Check server URLs and tokens
- **Permission errors**: Ensure NeXroll has access to storage paths
- **Thumbnail failures**: Verify FFmpeg installation

For more help, see [[Troubleshooting]].