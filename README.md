# Podman Container Backup Script

A robust bash script for backing up Podman containers by committing them to images and exporting them as tar files.

## Features

- **JSON Configuration**: Easy-to-configure JSON file for container IDs and export paths
- **Comprehensive Error Handling**: Clear error messages for all failure scenarios
- **Progress Feedback**: Detailed logging with color-coded output
- **Cron-Ready**: Designed for automated scheduling with cron
- **Cleanup**: Automatic removal of temporary images
- **Timestamped Backups**: Each backup includes a timestamp for easy identification

## Requirements

- Podman (installed and running)
- jq (for JSON parsing)
- Bash

## Installation

1. Make the script executable:
   ```bash
   chmod +x main.sh
   ```

2. Install required dependencies:
   ```bash
   # On Ubuntu/Debian
   sudo apt install podman jq
   
   # On CentOS/RHEL/Fedora
   sudo dnf install podman jq
   ```

## Configuration

Edit the `config.json` file to specify your containers and export path:

```json
{
  "containers": [
    "abc123def456",
    "def456ghi789",
    "ghi789jkl012"
  ],
  "export_path": "/backup/containers"
}
```

### Configuration Options

- `containers`: Array of container IDs to backup
- `export_path`: Directory where backup files will be saved

## Usage

### Manual Execution

```bash
# Use default config file (config.json in script directory)
./main.sh

# Use custom config file
./main.sh /path/to/custom-config.json
```

### Output

The script will create timestamped backup files in the specified export directory:
```
/backup/containers/
├── container_abc123de_20231225_143022.tar
├── container_def456gh_20231225_143025.tar
└── container_ghi789jk_20231225_143028.tar
```

### Logging

All operations are logged to `backup.log` in the script directory with timestamps and detailed information.

## Scheduling with Cron

Add entries to your crontab for automated backups:

```bash
# Edit crontab
crontab -e

# Add backup schedules
0 2 * * * /path/to/main.sh >> /var/log/podman-backup.log 2>&1
0 2 * * 0 /path/to/main.sh /path/to/weekly-config.json >> /var/log/podman-backup-weekly.log 2>&1
```

### Common Cron Schedules

- `0 2 * * *` - Daily at 2 AM
- `0 2 * * 0` - Weekly on Sunday at 2 AM
- `0 2 1 * *` - Monthly on the 1st at 2 AM
- `0 */6 * * *` - Every 6 hours

## Error Handling

The script handles various error scenarios:

- **Missing Dependencies**: Checks for Podman and jq availability
- **Invalid JSON**: Validates config file syntax
- **Missing Containers**: Reports when containers are not found
- **Permission Issues**: Checks write permissions for export directory
- **Export Failures**: Handles commit and export operation failures
- **Cleanup Issues**: Warns if temporary images cannot be removed

## Exit Codes

- `0`: All backups completed successfully
- `1`: One or more backups failed
- `2-255`: Script errors (missing dependencies, invalid config, etc.)

## Security Considerations

- Ensure the export directory has appropriate permissions
- Consider encrypting backup files for sensitive containers
- Use absolute paths in cron jobs to avoid PATH issues
- Monitor log files for failed backup attempts

## Troubleshooting

### Podman Not Found
```bash
# Check if Podman is installed
which podman

# Check if Podman is running
podman info
```

### jq Not Found
```bash
# Install jq
sudo apt install jq  # Ubuntu/Debian
sudo dnf install jq  # CentOS/RHEL/Fedora
```

### Permission Denied
```bash
# Check export directory permissions
ls -la /backup/containers

# Create directory with proper permissions
sudo mkdir -p /backup/containers
sudo chown $(whoami) /backup/containers
```

### Container Not Found
```bash
# List running containers
podman ps

# List all containers (including stopped)
podman ps -a

# Get container ID by name
podman ps -q --filter "name=container-name"
```

## Examples

### Basic Backup
```bash
# Backup all containers in config.json
./main.sh
```

### Custom Config
```bash
# Create custom config for specific containers
cat > production-config.json << EOF
{
  "containers": [
    "prod-web-abc123",
    "prod-db-def456"
  ],
  "export_path": "/backup/production"
}
EOF

# Run backup with custom config
./main.sh production-config.json
```

### Cron with Logging
```bash
# Add to crontab for daily backups with logging
echo "0 2 * * * /home/user/scripts/main.sh >> /var/log/podman-backup.log 2>&1" | crontab -
```

## Support

For issues, questions, or contributions, please refer to the project repository or contact the maintainer.