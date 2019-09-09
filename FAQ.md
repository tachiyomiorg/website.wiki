## Known issues
* Duktape errors in sources which use Cloudflare, but this has been fixed with the latest version of Tachiyomi. Update to the latest version on the download page

## Source requests
Please check whether an extension for that source already exists in the [list of supported sources](https://github.com/inorichi/tachiyomi/wiki/Extensions).

You can place your request in the [extensions repository](https://github.com/inorichi/tachiyomi-extensions/issues).

## Too soon or not planned yet

* Stream manga from computer. [#88](https://github.com/inorichi/tachiyomi/issues/88)
* Statistics. [#115](https://github.com/inorichi/tachiyomi/issues/115)
* Double page viewer. [#149](https://github.com/inorichi/tachiyomi/issues/149)
* Import bookmarks from Bato.to or Kissmanga. [#250](https://github.com/inorichi/tachiyomi/issues/250)

## Frequently Asked Questions

### Q: Why am I seeing 'java.lang Exception: Challenge not found`?
A: Try closing (force quit) and reopening Tachiyomi.

### Q: What are the most popular extensions? 
A: In order, it would be MangaDex, MangaSee, and MangaRock

### Q: Why don't I have extensions or any sources in the catalog? 

A: Tachiyomi 0.8.4 and above no longer have preinstalled extensions, so when upgrading or installing versions above this, installing the extensions you use will be required to install extensions from the extensions menu (the one with the puzzle piece)

A1: If you're getting a "Loader not implemented" error after clicking on a manga, you will need to reinstall the extensions you used to use. Which number in the menu corresponds to which is below. Be aware that Batoto is deprecated so you will need to migrate from that source to others.

1: Batoto

2: Mangahere

3: Mangafox

4: Kissmanga

5: Readmanga

6: Mintmanga

7: Mangachan

8: ReadMangaToday

9: Mangasee

10: WieManga

### Q: Why am I getting a 503 in (this source)?
A: This may be on account that the source you selected has Cloudflare protection on, so you will need to do a captcha through webview (Not your browser).
To do this, you will need to find a manga in your library that is from the source you're trying to access, tap on the overflow menu in the Info tab (3 dots), open in Webview, and do the captcha there (wait for the page to finish loading). Be sure to press back rather than exit the app and if that does not work, use the back arrow.

### Q: I lost everything, what now?
A: Tachiyomi is still in beta. Some design changes or unexpected errors may lead to data loss. While I try for them not to happen, sometimes it is unavoidable. To avoid this in the future, you can use the automatic backup feature in Settings. If your file manager supports it, you may even backup to Google Drive.

### Q: Any way to have automatic updates?
A: The Tachiyomi app now has in-app updating, so if you go to Settings > About > Version to check for updates, you can force an update there or wait for the app to notify you. 

### Q: Downloads are unstable.  
A: Be aware that it could be a network issue on your device or on the catalog you are trying to download from.

### Q: I have an issue with an source from an extension I downloaded.
A: Create your issue or see if it's already been listed [**here**](https://github.com/inorichi/tachiyomi-extensions/issues).

### Q: Why are some images not displayed?
A: Aside from network issues, it could be because the images are too big or the decoder doesn't support that image.

### Q: Some covers are white after restoring from backup.
A: The url to the cover has changed. To fix this, refresh the metadata of your library in Settings > Advanced.

### Q: I can't find a manga in MAL's search results.
A: You can search a manga from your MAL list like this: _my: \<manga\>_. [#65](https://github.com/inorichi/tachiyomi/issues/65)

### Q: Why do I get a 'App Not installed' error when installing?
A: F-Droid uses a different signing key than my release, so you can't switch between them. Nevertheless, you can backup and restore the data between versions. [#230](https://github.com/inorichi/tachiyomi/issues/230)

### Q: Can you make it possible to store manga on both internal storage and external sd card?
A: At the moment, no. You could try using symlinks (requires root)

### Q: Why do I see 'attempt to invoke virtual method 'com.hippo.unifile...', what can I do to fix it?
A: This error can be caused by a variety of reasons, all to do with storage.
1. Most commonly it is caused by full storage, check to see if your device or SD Card is full
2. Tachiyomi doesn't have access to SD card enabled in permissions for the app
3. If you're downloading and this error pops up, that means the app might not be able to access the folder you're trying to download to.
  * This may be because the folder is corrupted or does not exist. Use a file manager to check that the folder(s) actually exist and every folder in the sequence is available and accessible.
  * The drive you're writing to is corrupted. Check using a file manager to see if it is accessible.

### Q: What extensions are there in the multiextension extensions (Ex. Foolslide, Genkan, Madara)?
A:  
<details>
<summary>1. Comicake</summary>
<br>

+ Whim Scans 
+ Champion Scans
+ LetItGo Scans

</details>

<details>
<summary>2. Foolslide</summary>
<br>

+ Jamini’s Box
+ Helvetica Scans
+ Sense-Scans
+ Kirei Cake
+ Silent Sky
+ Mangatellers
+ Iskultrip Scans
+ Anata no Motokare
+ Death Toll Scans
+ DKThias Scanlations
+ World Three
+ Doki Fansubs
+ Yuri-ism
+ Ajia no Scantrad
+ One Time Scans
+ Tsubasa Society
+ MangaScouts
+ Storm in Heaven
+ Lilyreader
+ Midnight Haven
+ Russification/Русификация
+ Evil Flowers
+ AkaiYuhiMun team
+ LupiTeam
+ HentaiCafe
+ ShoujoSense
+ The Cat Scans
+ ShojouHearts

</details>

<details>
<summary>3. Genkan</summary>
<br>

+ Leviatan Scans
+ Psycho Play
+ One Shot Scans
+ KaguyaDex
+ Komi Scans
+ Hunlight Scans
</details>
   

<details>
<summary>4. Madara</summary>
<br>

+ Mangasushi
+ NinjaScans
+ ReadManhua
+ ZeroScans
+ IsekaiScans
+ Happy Tea Scans
+ Just For Fun
+ Agent of Change Translations
+ Kanjiku
+ KomikGo
+ Luxy Scans
+ Tritinia Scans
+ Tsubaki No Scan
+ Yokai Jump
+ ZManga
+ Mangazuki.me
+ Mangazuki.online
+ Mangazuki.club
+ 1st Kiss
+ Mangalike
+ Manga SY
+ Manhwa Club
+ WuxiaWorld
+ Yo Manga
+ ManyToon
+ Chibi Manga
</details>

<details>
<summary>5. My Manga Reader CMS</summary>
<br>

+ مانجا اون لاين
+ Read Comics Online
+ Biamam Scans
+ Fallen Angels
+ Hatigarm Scans
+ Mangawww Reader
+ ZXComic
+ White Cloud Pavilion
+ MangaTreat Scans
+ SOS Scanltaion
+ Scan FR
+ Scan VF
+ Komikid
+ ToraScans
+ Comic Space
+ Mangas Yuri
+ Dracaena
+ Nikushima
+ Anigai Clan
+ MangaHanta
+ Fallen Angel Scans
+ LeoManga
   + Mangadoor
   + Mangas.pw
   + HentaiShark
</details>

<details>
<summary>6. MangaCards</summary>
<br>

+ Valhalla Scans
+ NANI? Scans

</details>