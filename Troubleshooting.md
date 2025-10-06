# Troubleshooting

This page covers common issues and their solutions when using NeXroll.

## Installation Issues

### Installer Fails to Run

**Symptoms:** Installer won't start or shows error messages.

**Solutions:**
- Run installer as administrator
- Disable antivirus temporarily during installation
- Check Windows Event Viewer for detailed error messages
- Ensure .NET Framework is installed (usually included with Windows)

### FFmpeg Not Found

**Symptoms:** Thumbnails not generated, errors about missing FFmpeg.

**Solutions:**
- Re-run installer and select "Install FFmpeg via winget"
- Manually install FFmpeg and ensure it's in PATH
- Check FFmpeg installation: `ffmpeg -version`

### Service Installation Fails

**Symptoms:** Windows Service option fails during installation.

**Solutions:**
- Ensure administrator privileges
- Check if another NeXroll service is already installed
- Use `NeXrollService.exe remove` to clean up previous installations

## Connection Issues

### Cannot Connect to Plex

**Symptoms:** "Failed to connect to Plex server" error.

**Solutions:**
- Verify Plex server URL and port (usually 32400)
- Ensure Plex token is valid
- Check network connectivity between NeXroll and Plex
- Try using stable token method
- Use `/plex/probe` endpoint to diagnose connectivity

### Jellyfin Connection Issues

**Symptoms:** Cannot connect to Jellyfin server.

**Solutions:**
- Verify Jellyfin server URL and API key
- Ensure Jellyfin API key has sufficient permissions
- Check network connectivity

## Preroll Issues

### Thumbnails Not Generated

**Symptoms:** Prerolls upload but no thumbnails appear.

**Solutions:**
- Install FFmpeg (see Installation Issues above)
- Check FFmpeg path in system diagnostics
- Re-upload the preroll after FFmpeg installation
- Check logs for FFmpeg errors

### Prerolls Not Applying to Plex

**Symptoms:** Category applied but no prerolls in Plex.

**Solutions:**
- Verify Plex connection status
- Check path mappings in Settings
- Use "Test Translation" to verify path mappings
- Ensure preroll files are accessible to Plex
- Check Plex server logs

### External Folder Mapping Issues

**Symptoms:** Cannot map existing preroll directories.

**Solutions:**
- Ensure read permissions on the source directory
- Check UNC path format (use `\\server\share` format)
- Verify file extensions are supported
- Try Dry Run first to preview what will be imported

## Performance Issues

### Slow Thumbnail Generation

**Symptoms:** Thumbnails take long time to generate.

**Solutions:**
- Install FFmpeg for faster processing
- Reduce video file sizes
- Process thumbnails in batches

### High CPU/Memory Usage

**Symptoms:** NeXroll uses excessive system resources.

**Solutions:**
- Reduce concurrent operations
- Check for memory leaks in logs
- Restart NeXroll service
- Monitor system resources during operations

## Scheduler Issues

### Schedules Not Running

**Symptoms:** Scheduled preroll changes don't happen.

**Solutions:**
- Check scheduler status: `GET /scheduler/status`
- Verify schedule dates and times
- Check system timezone settings
- Review scheduler logs
- Manually trigger: `POST /scheduler/run-now`

### Wrong Prerolls Applied

**Symptoms:** Unexpected prerolls playing.

**Solutions:**
- Check active schedules and priorities
- Verify category contents
- Check fallback category settings
- Review scheduler logs

## System Tray Issues

### Tray Icon Not Visible

**Symptoms:** System tray icon missing after installation.

**Solutions:**
- Run "NeXroll Tray" from Start Menu
- Check if tray app is running in Task Manager
- Reinstall or repair installation
- Check Windows notification area settings

### Tray Menu Not Working

**Symptoms:** Clicking tray icon does nothing.

**Solutions:**
- Restart tray application
- Check tray app logs
- Reinstall tray component

## Windows Service Issues

### Service Won't Start

**Symptoms:** "Service did not respond in time" error.

**Solutions:**
- Stop any running NeXroll.exe processes
- Check service logs: `%ProgramData%\NeXroll\logs\service.log`
- Verify port 9393 is not in use
- Try starting service manually

### Service Crashes

**Symptoms:** Service stops unexpectedly.

**Solutions:**
- Check service logs for error details
- Verify all dependencies are installed
- Check system event logs
- Try running as portable app first

## Web UI Issues

### Cannot Access Web Interface

**Symptoms:** http://localhost:9393 not accessible.

**Solutions:**
- Verify NeXroll is running
- Check if port 9393 is blocked by firewall
- Try different browser
- Check for proxy settings
- Verify service is listening on correct port

### UI Not Loading Properly

**Symptoms:** Web interface shows errors or blank page.

**Solutions:**
- Clear browser cache
- Try incognito/private mode
- Check browser console for JavaScript errors
- Restart NeXroll service
- Check frontend asset loading

## File System Issues

### Permission Errors

**Symptoms:** Cannot write to preroll directories.

**Solutions:**
- Run NeXroll as administrator
- Check folder permissions
- Use different storage location
- Check disk space

### Path Mapping Errors

**Symptoms:** "Path translation failed" messages.

**Solutions:**
- Verify path mapping syntax
- Use "Test Translation" feature
- Check case sensitivity (Windows is case-insensitive)
- Ensure destination paths exist on Plex server

## Database Issues

### Database Corruption

**Symptoms:** Application crashes with database errors.

**Solutions:**
- Backup current database
- Check database file integrity
- Restore from backup if available
- Reinitialize database (last resort)

### Migration Errors

**Symptoms:** Errors during version upgrades.

**Solutions:**
- Check migration logs
- Manually run schema updates
- Restore from backup
- Contact support with error details

## Logging and Diagnostics

### Enable Debug Logging

To get more detailed logs:

1. Check default log locations:
   - Service: `%ProgramData%\NeXroll\logs\service.log`
   - App: `%ProgramData%\NeXroll\logs\app.log`
   - Tray: `%ProgramData%\NeXroll\logs\tray.log`

2. Use diagnostics endpoints:
   - `GET /system/db-introspect` - Database schema info
   - `GET /system/paths` - Path and permission info
   - `GET /diagnostics/bundle` - Download full diagnostics ZIP

### Common Log Messages

- **"FFmpeg not found"**: Install FFmpeg
- **"Path mapping failed"**: Check path mappings
- **"Connection timeout"**: Check network connectivity
- **"Permission denied"**: Run as administrator or check permissions

## Getting Help

If these solutions don't resolve your issue:

1. Gather diagnostics using `/diagnostics/bundle`
2. Check GitHub Issues for similar problems
3. Include relevant log excerpts
4. Describe your environment (OS, Plex/Jellyfin version, etc.)

## Prevention

To avoid common issues:

- Keep NeXroll updated
- Regularly backup your database and preroll files
- Test configurations before applying to production
- Monitor logs for early warning signs
- Use stable network connections