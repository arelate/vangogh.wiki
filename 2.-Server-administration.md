# Setting up GOG.com authorization with browser cookies

After you've installed `vangogh`, you need to authenticate GOG.com access by providing browser cookie data. 

To do that you need to run `import-cookies` command following [instructions here](https://github.com/boggydigital/coost?tab=readme-ov-file#importing-cookies-from-an-existing-browser-session) to copy GOG.com request cookies into that file.

As a result, you'll see a `cookies_gog_com.json` in the `input` folder.

If you want to de-authorize `vangogh` from accessing your remote GOG.com data - delete the `cookies_gog_com.json ` file. All the account specific data you'll have accumulated until that point will be preserved in `vangogh`.

## Migrating to version 1.2.5+ from earlier versions

In versions prior to 1.2.5 `vangogh` used different cookies file format. If you have `cookies.txt` in the `input` folder, follow these steps to migrate:

- Open `cookies.txt` in the `input` folder
- Copy cookies header you've added earlier (basically, everything _after_ `cookie-header=`, a `;` separated list of `name=value` pairs)
- Run `import-cookies {PASTE COOKIES HEADER CONTENT FROM THE PREVIOUS STEP}`
- If successful - you'll notice a new `cookie_gog_com.json` in the `input` folder
- Alternatively - follow [instructions here](https://github.com/boggydigital/coost?tab=readme-ov-file#importing-cookies-from-an-existing-browser-session) to get the cookie header value to use with `import-cookies` command

# Updating data

To update your data you can use `vangogh` with a CLI interface to get and maintain all the publicly available GOG.com data, including your account data (game installers):

- in the same folder with `compose.yml` config use `docker compose exec vangogh vangogh <command> <options>`
- most commonly you would run sync `docker compose exec vangogh vangogh sync -all` that gets all available data from GOG.com. 

Sync is optimized to get as little data as possible on each run - only the newly added images and updated installers. There is no great way to determine if metadata was updated remotely, so all of it is fetched on each sync - however upon doing that `vangogh` would know exactly what changed and use this information to optimize decisions. You can also create scheduled runs of synchronization (e.g. with cron) to keep your data fresh. We recommend running sync no more often than every 24 hours. 

## Disk space requirements

Please note that all data === a lot of data, so make sure you have space available for `-all` or use specific options to get what you need (any combination of `-description-images -images -screenshots -videos-metadata -downloads-updates`)

Here are few estimates of how much space you'll need for each type of data:

- metadata (GOG, Steam, PCGamingWiki, HLTB, ProtonDB data for GOG products): 1Gb
- images, including screenshots: 68Gb
- description items: 19Gb
- product installers estimates (done with `size` command): 
  - 6.5Tb/1000 products for all operating systems (Windows, macOS, Linux) for the 10 most common languages installers, DLCs, extras
  - 4.5Tb/1000 products for all operating systems (Windows, macOS, Linux), English installers, DLCs, extras 
  - 3.3Tb/1000 products for Windows, English installers, DLCs, extras
  - 1.0Tb/1000 products for macOS, English installers, DLCs, extras
  - 0.6Tb/1000 products for Linux, English installers, DLCs, extras

`vangogh` directories allow you to use the best storage type for each data type. For example you might want to store installers, checksums and logs on slower HDDs as those are typically written and read sequentially. Metadata and images on the other hand would benefit from faster SSDs if you're using `vangogh` as a web frontend for your data.

# Downloads layouts

`vangogh` supports two ways product directories will be created in the downloads directory:
- `flat`, the default behavior. If you don't specify downloads layout - you'll get this layout. In this layout product directories will be placed as-is in the downloads directory. For example for a product with a slug "abc", you'll get "{downloads directory}/abc". This is the default layout used by some other GOG downloads tools and might allow easier integrations. Please note that you might start experiencing performance issues with larger libraries, proceed with caution!
- `sharded`. Product directories will be placed in a first-letter parent directory under downloads directory. For example for a product with a slug "abc", you'll get "{downloads directory}/a/abc". This is done to minimize the impact of large number of child objects in a directory that might impact certain filesystems.

In order to change download layouts please use the following steps:
- backup local data (run `backup` on your `vangogh` instance)
- run `relayout-downloads -from {from} -to {to}`, where {from}, {to} are either `flat` or `sharded` depending on your needs
- specify `VANGOGH_DOWNLOADS-LAYOUT={new-layout}` in the `compose.yml` (see the example [above](#Installation))
- recreate the container and restart `vangogh`

# Taking care of your data

Syncing data keeps it in sync with GOG.com. As part of this process some data is left on the system and `vangogh` provides few ways to clean up and vet the data:

- `cleanup` will take care of older downloads versions. `cleanup -all -test` will enumerate all installers that are not linked to most current data. `cleanup -all` (without `-test`) will delete that data.
- `vet` will take care of various data problems, such as local-only images, old logs, etc. `vet -all` will run series of tests of data and print out recommendations. `vet -all -fix` will also attempt to repair the problem.
- `validate` will test installers you've downloaded using validation files provided by GOG.com. `validate -all-not-valid` will do that for all installers that are not in valid state. Please note that GOG.com is missing validation files for some installers and this will not be considered a critical error - you can use `vet` to generate missing checksums (by computing them locally - won't validate data validity, but will help maintain data consistency over time). 