# NAS Storage Layout

## Hardware
- OS: Ubuntu 24.04 LTS
- Processor: Intel Core i5-3210M
- RAM: 8 GB approximately
- Primary disk: WD Blue 500 GB SSD
- Root filesystem: ext4

## NAS Storage
Root path: /srv/nas

### Shared Files
- shared/documents
- shared/photos

### Media Server
- media/movies
- media/tvshows
- media/music

### Backups
- backups/windows
- backups/linux

## Notes
- Existing Ubuntu SSD is used.
- No disk formatting performed.
- No repartitioning performed.
- External Toshiba drive remains unchanged.
- Backups on the NAS SSD require a separate
  independent copy for disk-failure protection.
