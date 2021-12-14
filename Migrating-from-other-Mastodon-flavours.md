| ⚠️ |_This page is a work in progress; feel free to edit, but please do not try this on production instances_|
-|-

Disclaimers
==
> This procedure is based on [mastodon][masto] and [glitch-soc][glitch] documentation.
It has been used successfully at least twice on instance <https://fedi.lewactwo.pl>.  

> The procedure have been used with success to migrate a YunoHost based instance from `glitch-soc` to Ecko version [2021.12.09~ynh1][ecko_ynh]. However, there is no good reason why it wouldn't work in different environment with slight modifications. 

YunoHost based instance
==
Prepare  
--
Before the migration make sure that you have backed up all the necessary components of your instance. In case of YunoHost powered servers, backing up the app requires only one command:
```bash
sudo yunohost backup --apps glitchsoc
```
Or if you use plain Mastodon
```bash
sudo yunohost backup --apps mastodon
```
  
Once you secure app backup - in case of migration failure - you can proceed exporting data from your old node. For migration to work fully, you need three essential items:
- application environment config
- database contents
- site media 
  
To get them, first go to your app location (on YunoHost it should be placed in `/var/www/glitchsoc/live/`)
 
(if you don't use Glitch, replace `glitchsoc` with `mastodon`).  
Once you are there, copy the `.env.production` file somewhere safe - it contains lots of static configuration options, as well as your LDAP config.

Next we'll export the media files, but first we should clean them up. Because Mastodon (and other Fediverse nodes) by default copies all the federated content locally, your media storage will probably grow fast and grow big.  

Of course there is no need for us to export all the external media before migration, so we will save some time (and disk space) by trimming it beforehand. From your app directory execute the command 
```
RAILS_ENV=production ./bin/tootctl media remove
```
Once it's done you can copy your `./public/system` directory, which contains all the media (now only local files uploaded directly to your instance) to some secure location; it seems logical to use the same place you put the environment config before. I personally suggest using `rsync -avz --progress --partial` for this.  

Remove old instance
==
Install Ecko
==
Clean defaults
==
Import data
==
Finalize migration
==
Test
==
[masto]:https://docs.joinmastodon.org/admin/migrating/
[glitch]:https://glitch-soc.github.io/docs/
[ecko_ynh]:https://github.com/YunoHost-Apps/ecko_ynh