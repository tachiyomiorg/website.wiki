# Frequently Asked Questions
* [Why am I seeing "java.lang Exception: Challenge not found"?](#why-am-i-seeing-javalang-exception-challenge-not-found)
* [What are the most popular extensions?](#what-are-the-most-popular-extensions)
* [Why don't I have extensions or any sources in the catalog?](#why-dont-i-have-extensions-or-any-sources-in-the-catalog)
* [Why am I getting a 503 in (this source)?](#why-am-i-getting-a-503-in-this-source)
* [I lost everything, what now?](#i-lost-everything-what-now)
* [Any way to have automatic updates?](#any-way-to-have-automatic-updates)
* [Downloads are unstable.](#downloads-are-unstable)
* [I have an issue with an source from an extension I downloaded.](#i-have-an-issue-with-an-source-from-an-extension-i-downloaded)
* [Why are some images not displayed?](#why-are-some-images-not-displayed)
* [Some covers are white after restoring from backup.](#some-covers-are-white-after-restoring-from-backup)
* [I can't find a manga in MAL's search results.](#i-cant-find-a-manga-in-mals-search-results)
* [Why do I get a 'App Not installed' error when installing?](#why-do-i-get-a-app-not-installed-error-when-installing)
* [Can you make it possible to store manga on both internal storage and external sd card?](#can-you-make-it-possible-to-store-manga-on-both-internal-storage-and-external-sd-card)
* [Why do I see "attempt to invoke virtual method 'com.hippo.unifile...'", what can I do to fix it?](#why-do-i-see-attempt-to-invoke-virtual-method-comhippounifile-what-can-i-do-to-fix-it)
* [What extensions are there in the multiextension extensions (Ex. Foolslide, Genkan, Madara)?](#what-extensions-are-there-in-the-multiextension-extensions-ex-foolslide-genkan-madara)
##

### Why am I seeing 'java.lang Exception: Challenge not found`?
Try closing (force quit) and reopening Tachiyomi.
##

### What are the most popular extensions? 
In order, it would be MangaDex, MangaSee, and MangaRock
##

### Why don't I have extensions or any sources in the catalog? 

**A:** Tachiyomi 0.8.4 and above no longer have preinstalled extensions, so when upgrading or installing versions above this, installing the extensions you use will be required to install extensions from the extensions menu (the one with the puzzle piece)

**B:** If you're getting a "Loader not implemented" error after clicking on a manga, you will need to reinstall the extensions you used to use. Which number in the menu corresponds to which is below. Be aware that Batoto is deprecated so you will need to migrate from that source to others.

<details>
  <summary><b>Click to expand list!</b></summary>
  <br>

> 1. Batoto
>
> 1. Mangahere
>
> 1. Mangafox
>
> 1. Kissmanga
>
> 1. Readmanga
>
> 1. Mintmanga
>
> 1. Mangachan
>
> 1. ReadMangaToday
>
> 1. Mangasee
>
> 1. WieManga

</details>

##

### Why am I getting a 503 in (this source)?
This may be on account that the source you selected has Cloudflare protection on, so you will need to do a captcha through webview (Not your browser).
To do this, you will need to find a manga in your library that is from the source you're trying to access, tap on the overflow menu in the Info tab (3 dots), open in Webview, and do the captcha there (wait for the page to finish loading). Be sure to press back rather than exit the app and if that does not work, use the back arrow.
##

### I lost everything, what now?
Tachiyomi is still in beta. Some design changes or unexpected errors may lead to data loss. While I try for them not to happen, sometimes it is unavoidable. To avoid this in the future, you can use the automatic backup feature in Settings. If your file manager supports it, you may even backup to Google Drive.
##

### Any way to have automatic updates?
The Tachiyomi app now has in-app updating, so if you go to Settings > About > Version to check for updates, you can force an update there or wait for the app to notify you. 
##

### Downloads are unstable.  
Be aware that it could be a network issue on your device or on the catalog you are trying to download from.
##

### I have an issue with an source from an extension I downloaded.
Create your issue or see if it's already been listed [**here**](https://github.com/inorichi/tachiyomi-extensions/issues).
##

### Why are some images not displayed?
Aside from network issues, it could be because the images are too big or the decoder doesn't support that image.
##

### Some covers are white after restoring from backup.
The url to the cover has changed. To fix this, refresh the metadata of your library in Settings > Advanced.
##

### I can't find a manga in MAL's search results.
You can search a manga from your MAL list like this: _my: \<manga\>_. [#65](https://github.com/inorichi/tachiyomi/issues/65)
##

### Why do I get a 'App Not installed' error when installing?
F-Droid uses a different signing key than my release, so you can't switch between them. Nevertheless, you can backup and restore the data between versions. [#230](https://github.com/inorichi/tachiyomi/issues/230)
##

### Can you make it possible to store manga on both internal storage and external sd card?
At the moment, no. You could try using symlinks (requires root).
##

### Why do I see "attempt to invoke virtual method 'com.hippo.unifile...'", what can I do to fix it?
This error can be caused by a variety of reasons, all to do with storage.
1. Most commonly it is caused by full storage, check to see if your device or SD Card is full
2. Tachiyomi doesn't have access to SD card enabled in permissions for the app
3. If you're downloading and this error pops up, that means the app might not be able to access the folder you're trying to download to.
   * This may be because the folder is corrupted or does not exist. Use a file manager to check that the folder(s) actually exist and every folder in the sequence is available and accessible.
   * The drive you're writing to is corrupted. Check using a file manager to see if it is accessible.
##

### What extensions are there in the multiextension extensions (Ex. Foolslide, Genkan, Madara)?

<details>
  <summary><b>Click to expand list!</b></summary>
<br>
<details>
<summary>1. <b>Comicake</b></summary>
<br>

> + Whim Scans 
> + Champion Scans
> + LetItGo Scans

</details>

<details>
<summary>2. <b>Foolslide</b></summary>
<br>

> + Jamini’s Box
> + Helvetica Scans
> + Sense-Scans
> + Kirei Cake
> + Silent Sky
> + Mangatellers
> + Iskultrip Scans
> + Anata no Motokare
> + Death Toll Scans
> + DKThias Scanlations
> + World Three
> + Doki Fansubs
> + Yuri-ism
> + Ajia no Scantrad
> + One Time Scans
> + Tsubasa Society
> + MangaScouts
> + Storm in Heaven
> + Lilyreader
> + Midnight Haven
> + Russification/Русификация
> + Evil Flowers
> + AkaiYuhiMun team
> + LupiTeam
> + HentaiCafe
> + ShoujoSense
> + The Cat Scans
> + ShojouHearts

</details>

<details>
<summary>3. <b>Genkan</b></summary>
<br>

> + Leviatan Scans
> + Psycho Play
> + One Shot Scans
> + KaguyaDex
> + Komi Scans
> + Hunlight Scans
</details>
   

<details>
<summary>4. <b>Madara</b></summary>
<br>

> + Mangasushi
> + NinjaScans
> + ReadManhua
> + ZeroScans
> + IsekaiScans
> + Happy Tea Scans
> + Just For Fun
> + Agent of Change Translations
> + Kanjiku
> + KomikGo
> + Luxy Scans
> + Tritinia Scans
> + Tsubaki No Scan
> + Yokai Jump
> + ZManga
> + Mangazuki.me
> + Mangazuki.online
> + Mangazuki.club
> + 1st Kiss
> + Mangalike
> + Manga SY
> + Manhwa Club
> + WuxiaWorld
> + Yo Manga
> + ManyToon
> + Chibi Manga
</details>

<details>
<summary>5. <b>My Manga Reader CMS</b></summary>
<br>

> + مانجا اون لاين
> + Read Comics Online
> + Biamam Scans
> + Fallen Angels
> + Hatigarm Scans
> + Mangawww Reader
> + ZXComic
> + White Cloud Pavilion
> + MangaTreat Scans
> + SOS Scanltaion
> + Scan FR
> + Scan VF
> + Komikid
> + ToraScans
> + Comic Space
> + Mangas Yuri
> + Dracaena
> + Nikushima
> + Anigai Clan
> + MangaHanta
> + Fallen Angel Scans
> + LeoManga
>    + Mangadoor
>    + Mangas.pw
>    + HentaiShark
</details>

<details>
<summary>6. <b>MangaCards</b></summary>
<br>

> + Valhalla Scans
> + NANI? Scans

</details>

</details>