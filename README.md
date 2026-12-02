# Brickability

![Brickability logo: two yellow building bricks with Braille dots on top, one labeled BRICK and the other ABILITY, with sound waves on each side. Beside them, a minifigure in a red cap and dark glasses holds a white cane, building with a red brick next to a golden retriever puppy, and a red accessibility symbol.](logo.jpg)

Brickability lets a blind builder build a LEGO set on their own. It turns a set's picture booklet into text that a screen reader reads aloud: a web page, or printable text for a printer or a braille embosser. It gets the parts list with colors, sorts the pieces into bags and steps, and uses a camera to name a piece and say where it goes, check a sticker, and name the figure in a sealed minifigure box.

Besides LEGO, it opens sets from **Brickcraft**, **COBI**, **KRE-O**, **Lumibricks** and **MEGA**, whose bricks fit LEGO's and whose instructions are online. When you don't know who makes a set, your AI service can search the web for it.

To provide feedback, email [brickability@gmail.com](mailto:brickability@gmail.com)

## About this repository

This repository holds only the released versions of Brickability, ready to install, and this guide. It does not hold the source code, which is kept private. There is nothing here to build.

Each release is on the [Brickability releases page](https://github.com/trodick/brickability-releases/releases). There are two kinds:

- **Windows**, named such as "Brickability 5.3.0", with tags such as `v5.3.0`. It runs on Windows 10 and Windows 11, with NVDA, JAWS or Narrator.
- **Android**, named such as "Brickability for Android 1.0.0", with tags such as `android-v1.0.0`. It runs on Android 10 or later, with TalkBack.

The two do the same things, and read the same: a set converted on the phone gives the same file as one converted on Windows. Where they differ, this guide says so, with headings and labels that name Windows or Android. The Android version also gives guided framing: whenever the camera is in use, the phone tells you how to move it until the picture is right. From Android version 1.1.0, in a dim room the phone also turns on its own light, and the camera focuses on its own. From Android version 1.4.0, every scanner guides you, and when the picture is right it says so, vibrates twice and flashes a large yellow In position sign for anyone with some sight; the phone also says when it turns its light on, and Brickability updates itself.

## What it does

You type a set name or number. Brickability finds the set, lists its instruction booklets, and gets the parts list. It then converts a booklet into text, one page at a time. The text says which parts each step needs, where each part goes, and when a new numbered bag starts. Parts are described by color, shape and size in studs, such as "Red plate 2 by 4". The parts list and the steps are saved together in one web page (an HTML file) that opens in any web browser, or in a plain text file. Every file has the same four headings: **About this set**, **Sorting guide**, **Building instructions** and **Missing pieces**. Booklets, bags, stickers and steps have their own headings under those, so a screen reader's heading keys jump straight to the next bag or step.

The file opens with a sorting guide, so you can sort each bag into piles before you build. It suggests bead organizers, then lists each bag's pieces and its steps in order, for example "Step 1, 1 Green Plate Round 8 by 8: Place the large round Green plate 8 by 8 on a hard, flat surface. Then step 2, 2 Red Brick 2 by 2: Put one Red brick 2 by 2 in the back left corner."

The **Piece scanner** uses a camera to tell you a piece's color and size, and says where it goes, for example "Place this red 2 by 2 piece in the back left corner of the plate."

The **Minifigure scanner** reads the code on the bottom of a sealed Collectible Minifigures box and tells you which figure is inside, and checks a figure you have put together for parts on backwards or sideways.

The **Insiders points scanner** reads the LEGO Insiders points code in a paper booklet and opens its link, so you can claim the points.

## What you need

On both:

- **An internet connection**, to find sets and convert booklets.
- **A free Brickset API key**, to find LEGO sets and their booklets. Other brands' sets need no key.
- **A free Rebrickable API key**, for LEGO parts lists, minifigures and alternate builds.
- **A key for one AI service**, to turn booklet pages into text: Ollama cloud (recommended), Google Gemini (free, but only about 20 pages a day), or Claude (paid). See "Where the information comes from" below.

### What you need on Windows

- **Windows 10 or Windows 11**, 64-bit.
- **A screen reader** such as NVDA (free from [the NV Access website](https://www.nvaccess.org)), JAWS or Narrator. Brickability works without one too: everything is shown on screen, and the scanners speak with the Windows voice.
- **A webcam** for the Piece scanner and the Minifigure scanner, mounted above a plain sheet of paper and looking straight down. Everything else works without one.
- About **300 MB** of free disk space, plus room for downloaded booklets.

You do not need Python or anything else: the release contains everything.

### What you need on Android

- **An Android phone with Android 10 or later**, with TalkBack, or without: the phone then says the camera's results in its own voice.
- **For the camera: a sheet of Letter paper**, white on a dark table, or dark paper on a light table for white and light gray pieces. The camera on the back of the phone is used; you hold your camera above the sheet, pointing down.
- **For voice commands (optional): the phone's microphone and speech recognition.** Most phones have both; if not, installing the Google app adds speech recognition.
- The app is made for phones' ARM processors, as almost every Android phone has; a rare phone or Chromebook with an Intel processor can't install it.

## Installing

### Installing on Windows

1. On the [Brickability releases page](https://github.com/trodick/brickability-releases/releases), open the newest Windows release, named such as "Brickability 5.3.0", and download **Brickability_Setup.exe**.
2. Run **Brickability_Setup.exe**. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. See "Windows SmartScreen" under "If something goes wrong on Windows" for why.
3. The wizard installs Brickability for your Windows account only, so it does not ask for an administrator password. To install it for everyone who uses the computer, choose that on the first page instead; Windows then asks for administrator rights.
4. Leave **Create a desktop shortcut** ticked if you want one. Choose **Next**, then **Install**.
5. On the last page, **Read the Brickability guide** is ticked: it opens the guide in your web browser. Tick **Start Brickability** to start it straight away. Choose **Finish**.

Brickability is now in the Start menu under **Brickability**, with **Brickability guide** (the guide, as a web page that opens in your web browser; press H to move from heading to heading) and an uninstaller beside it. To start it, press the Windows key, type **Brickability**, and press Enter, or use the desktop shortcut.

**Updating:** run the newer Brickability_Setup.exe. It replaces the old version and keeps all your converted pages, settings and keys. If Brickability is open, the installer offers to close it first.

**Uninstalling:** open Windows **Settings**, then **Apps**, then **Installed apps**, find **Brickability** and choose **Uninstall**. Or use **Uninstall Brickability** in its Start menu folder. Your own files are kept: converted pages and settings in `%LOCALAPPDATA%\Brickability`, the instructions you saved wherever you saved them, and your keys in Credential Manager. To remove those too, see "Where things are stored".

The release also has `manifest.json`, the list of every file in that version with its size and fingerprint. You don't need to download it; Brickability's self-test uses its own copy to check that no installed file is damaged or missing.

### Installing on Android

1. On the phone, open the [Brickability releases page](https://github.com/trodick/brickability-releases/releases).
2. Under the newest "Brickability for Android" release, choose the file that ends in `-android.apk` to download it. An APK is an Android app's installer file.
3. Open the downloaded file. The first time, Android asks whether your web browser may install apps: choose Settings, turn on "Allow from this source", then go back and choose Install. Google Play Protect may then say the app is unknown to it, or offer to scan it: choose Install anyway (it may be under More details), or let it scan, then install.
4. From version 1.4.0, Brickability offers each newer version itself (see Updates on Android). To go from an earlier version to 1.4.0, download its file and install it the same way. Your keys, settings and converted pages are kept.

The `.sha256` file beside each APK holds its checksum: a code anyone can use to confirm the download was not changed.

### Updates on Android

From version 1.4.0, when Brickability opens it looks on this releases page for a newer Android version; from version 1.5.0 it also looks every hour while it is on screen. If there is one, a dialog says which version it is, what is new in it, and about how large it is, with two buttons:

- **Update now** downloads the new version and checks that it arrived whole, against the release's checksum. Android then asks you to confirm the install, and Brickability is replaced. Your keys, settings and converted pages are kept. The first time, Android may ask you to allow Brickability to install apps: turn on "Allow from this source", then go back.
- **Later** keeps the version you have. Brickability does not ask about that version again by itself.

In **Keys and settings**, under Updates, **Check for updates** looks at once and always answers, even for a version you chose Later for. **Check for updates automatically** (called **Check for updates when Brickability opens** before version 1.5.0) turns these checks off or on; choose Save after changing it. No AI service is used, and no key is needed.

## Your keys

### Where the information comes from

This table lists each source Brickability uses, what it gives, and which key it needs.

| What | From | Key needed |
|---|---|---|
| Sets and instruction booklets | [Brickset](https://brickset.com) | Brickset API key, free |
| Parts lists | [Rebrickable](https://rebrickable.com) | Rebrickable API key, free |
| Reading the booklet pictures | [Ollama cloud](https://ollama.com), recommended | Ollama API key |
| Reading the booklet pictures, alternative | [Google Gemini](https://aistudio.google.com) | Gemini API key, free |
| Reading the booklet pictures, alternative | Claude, from Anthropic | Claude API key, paid |
| Brickcraft sets and instruction booklets | A list built into Brickability, copied from [Brickcraft's instructions page](https://shopbrickcraft.com/pages/building-instructions) | None |
| COBI, KRE-O and Lumibricks sets | Lists built into Brickability, copied from [COBI's manuals catalog](https://cobi.pl/katalog-instrukcji), [Hasbro's instructions site](https://instructions.hasbro.com) and [Lumibricks' manuals library](https://manuals.lumibricks.com/) | None |
| MEGA sets | [Mattel's instruction sheets](https://service.mattel.com), by the product code on the box | None |

### Getting your keys

Open **Keys and settings** in Brickability. Below each key box is a link that opens the page where you get that key.

- **Brickset:** log in or create a free account, then request a key on [Brickset's API key request page](https://brickset.com/tools/webservices/requestkey).
- **Rebrickable:** create a free account and sign in. Open your account **Settings**, then choose **API keys** and create a key.
- **Ollama:** sign in, then create a key on [Ollama's API keys page](https://ollama.com/settings/keys). A booklet page costs between about a tenth of a cent and one cent of Ollama usage. A whole set of about 70 pages costs well under a dollar.
- **Google Gemini:** sign in with a Google account, then create a key on [Google AI Studio's API key page](https://aistudio.google.com/app/apikey). The free service allows only about 20 pages a day for each model. It is also often busy, so a booklet can take several days.

### Entering and checking your keys

The first time Brickability opens, it asks for your keys. On Android, it asks for your Brickset key and opens **Keys and settings**.

When you save your keys (**OK** on Windows, **Save** on Android), each key you changed is checked with its service: one free request each (Brickset's own key check, Rebrickable's color list, Ollama's balance, and the model lists of Google Gemini and Claude), so no AI credit is spent. A key the service refuses is not saved, and the key you had before is kept; Brickability says which, such as "The Gemini key was refused by Google, so the key saved before is kept." On Windows, if a service can't be reached, Brickability asks whether to save that key anyway.

**On Windows**, keys are kept in Windows Credential Manager. **On Android**, keys are kept encrypted on the phone and never written to a file. On the phone, **Show keys** shows what you typed.

### Moving your keys from Windows to your phone

If you use Brickability on Windows, you don't need to type your keys again on the phone. Once a key is saved on Windows, two more buttons appear in **Keys and settings** there. Both use only your saved keys: if a box has a change you have not saved, they say so first. Both check your saved keys again, and never send a key its service refuses.

- **Show settings for my phone** (Alt+S) shows a large QR code. On the phone, open Keys and settings and choose **Scan a code from the Windows app**, then hold the phone up to the computer screen, about an arm's length away. The phone says which way to move, vibrates when it has read the code, and asks whether to save what it found. Anyone who can see the code can read your keys, so close the window when you are done. A new code is made every 3 minutes, and the phone refuses a code more than 6 minutes old, so an old photo of it can't be used later. When the phone and the computer are on the same Wi-Fi, the window on the computer closes on its own once the phone has saved the settings.
- **Save keys file for my phone** (Alt+F) saves a text file with one key per line (one `service: key` per line, such as `brickset: ...`). Send it to the phone (by email or a cable), import it there with **Import keys from a file**, then delete it: it holds your keys as plain text.

## Finding a set

### Choosing the brand

The choices are **LEGO**, **Brickcraft**, **COBI**, **KRE-O**, **Lumibricks**, **MEGA**, and **All brands: not sure, also search the web**. Brickability remembers your choice.

**On Windows**, when Brickability opens, it asks **"Which brand of set are you looking for?"** with a button for each brand: **LEGO** (Alt+L), **Brickcraft** (Alt+B), **COBI** (Alt+C), **KRE-O** (Alt+K), **Lumibricks** (Alt+M), **MEGA** (Alt+E), and **All brands: not sure, also search the web** (Alt+A). The brand you chose last time has the focus, so pressing Enter keeps it; Escape keeps it too. You can change the brand at any time with the **Brand** dropdown (Alt+R), which has the same choices.

**On Android**, the question is not asked when Brickability opens, since a phone is opened far more often. Instead, the Brand button at the top of the first screen says which brand you are looking for, such as "Brand: LEGO". It starts as LEGO. To change it, choose the Brand button, then a brand. The brand in use is selected, and Cancel keeps it.

### Searching

**On Windows:**

1. Start Brickability from the Start menu or the desktop shortcut.
2. Type a set name or number, such as `11511` or `Water Lilies`, and press Enter. When you type a set number, the set with that number is listed first, even if it is retired or was a gift with purchase.
3. Brickability selects the first matching set, moves you to the **Get details** button, and says which set is selected, such as "1 set found and selected: Water Lilies, set 11511-1, 259 pieces, 2026. Press Enter to get its details." Press Enter to get that set's details. To choose a different set, press Shift+Tab to go to **Matching sets**, choose one with the arrow keys, and press Enter. The parts list appears in the text box.

**On Android:** type a set name or number in **Set name or number** and choose **Search**. After a search, the focus moves to the first matching set; choose a set to open it. A set number also finds retired and gift-with-purchase sets.

### All brands

**All brands** is for a set when you don't know who made it. Type its name or number and search. Brickability then:

- looks for it in LEGO's sets (with your Brickset key) and in its lists of Brickcraft, COBI, KRE-O and Lumibricks sets (and MEGA's, when you type a MEGA product code), and
- asks the AI service chosen in Keys and settings to search the web for which brands make that set, or similar sets: the brand, the set's name and number, its pieces, and whether that brand puts its instructions online.

When the search is done, what was found opens: how many sets matched in each brand, then what the web search found, in plain sentences. On Windows it opens in a window: read it with the arrow keys, then press Escape or Close. On Android it opens in the reader. The sets found are then in the list of matching sets, each marked with its brand, ready to open. A set from a brand Brickability doesn't know can't be opened yet, but the findings say where its instructions are.

Each web search is one request to your AI service. Ollama uses its web search with your Ollama key; Google Gemini uses Google Search (Google gives a number of free searches each month); Claude uses Anthropic's web search, which Anthropic charges for per search, on top of the request. A search is saved for 30 days, so typing the same words again shows the saved answer without a new request.

### Brickcraft sets

Brickcraft makes building sets that fit with LEGO bricks, such as the Grinch Wreath and the Bricktanicals flowers. To build one, choose **Brickcraft** as the brand.

Type a set name, number or theme, such as `Grinch`, `72120` or `Bricktanicals`, and search. Type `all` to list every Brickcraft set. No Brickset key or internet is needed for the search: Brickability has its own list of Brickcraft sets, with each set's name, theme, number, pieces, year and the link to its instructions PDF, copied from Brickcraft's Building Instructions page in November 2026. The search is instant. Then carry on as for a LEGO set.

What is different for a Brickcraft set:

- **No parts list for the whole set.** Brickcraft publishes none that Brickability can read, so each step's pieces are given with the step, and the sorting guide counts them as pages are converted.
- **Missing pieces** says how to ask Brickcraft for a replacement: its Replacement Parts form at parts.shopbrickcraft.com/request, with the set name and number and a description of each missing piece. Brickcraft has no piece numbers, so each piece is listed by color, shape and size, with the steps that use it.
- **No light kit question** at the start, no alternate builds or 3 in 1 question, and no minifigure list from Rebrickable. On Windows, the Light kit button still adds a kit if you have one.
- **The description** comes from the booklet only.

**A set that is not listed.** The last item in the list of matching sets is always for a set that is not listed, such as "My Brickcraft set is not listed: use its instructions PDF file or web link". Choose it for a new set Brickability does not know yet. Type the set's name as printed on the box, then Brickability offers to open Brickcraft's Building Instructions page in your web browser, where you open the set and use **Download PDF Instructions**. Then choose the downloaded file, or paste the link of Download PDF Instructions. Five bundles, such as the Peeps Easter Basket Bundle, have no instructions link, because their Brickcraft pages have none: build each set in the bundle on its own, or Brickability asks for a PDF the same way. A 3 in 1 set with a booklet for each model, such as the 3 in 1 Gingerbread House, asks which booklet to convert, or all of them, as a LEGO set with several booklets does.

### Other brands: COBI, KRE-O, Lumibricks and MEGA

These brands put their instructions online, so Brickability can open their sets the same way as Brickcraft's. Choose the brand, type a set name or number, and search. No Brickset key is needed. What is different from a LEGO set is the same as for Brickcraft (above): no parts list for the whole set, no light kit question, and **Missing pieces** says how to ask that brand for a piece, listing each piece by color, shape and size. The last item in the list of matching sets is always "My ... set is not listed", for a set Brickability doesn't know: you give its PDF file or link, as for Brickcraft.

- **COBI** (from Poland; sold widely in the US): 389 sets from COBI's online manuals catalog, such as Action Town, Armed Forces, Small Army and Pirates. Type a name, number or series, such as `Leopard` or `2620`. COBI shows its online instructions as pictures of each page, not as a PDF, so Brickability downloads the pictures and joins them into one PDF; this takes about half a minute for a small set. Some names are in Polish, as COBI writes them. COBI's current World War II sets are **not** in its online catalog, so they aren't in the list either. Missing pieces points to COBI's Missing blocks form.
- **KRE-O** (Hasbro, no longer made): the 25 sets whose instructions Hasbro still keeps online, mostly Transformers, CityVille and Trolls. Type a name or number, such as `Bumblebee` or `36421`. Hasbro may have no spare pieces left; Missing pieces says how to ask Hasbro Consumer Care.
- **Lumibricks** (lit building sets, shipped from the US): 166 sets from Lumibricks' manuals library, many with 2 or 3 books. Type a name, number or theme, such as `Edinburgh` or `Cyberpunk`. Missing pieces gives Lumibricks' support email and what to send.
- **MEGA** (Mattel): MEGA has no list to search, so type the **product code** printed on the box, such as `GFF24` (letters and numbers). Brickability gets Mattel's instruction sheet for that code. If there is none, it says so. Some MEGA sheets cover only the main model; other builds are in Mattel's MEGA app.

## Opening a LEGO set

When a LEGO set opens, Brickability may ask these questions, each once.

### Alternate builds

If Rebrickable lists **alternate builds** for the set (models fans designed from its pieces, called MOCs, common for sets such as Speed Champions), Brickability first asks whether you want to build the original set or one of them. Each is listed with its name, designer and piece count. If you choose an alternate build, Brickability gets its own parts list from Rebrickable, and it gets its own file, such as `Rally Car alternate build of Ferrari 812.html`. Its instructions come from the designer, not from LEGO, so Brickability offers to open its Rebrickable page in your web browser. Sign in there and download the PDF (many are free; some are paid), then choose the file, or type a link to the PDF. Light kit questions are skipped for alternate builds. This needs your Rebrickable key. Rebrickable does not share most alternate builds' own parts lists, so Brickability then uses the original set's parts list, and says so at the top of it.

### Creator 3 in 1 sets

If the set is a **Creator 3 in 1** set, Brickability instead first asks which of its 3 models you are going to build. Model 1 is the main model on the front of the box, and has the set's name. Models 2 and 3 are named too, such as "Model 2, Lizard" and "Model 3, Owl" for Orange Cat: the first time you open the set, Brickability downloads their booklets and asks the AI service in Keys and settings to name each model from its booklet's cover (one small picture each, one request each), and keeps the names. With no API key, or if a name cannot be read, the model is just numbered. All of a model's booklets go into one file for that model, named by the model, and the booklet to convert next is selected for you. If all 3 models share one booklet, convert only your model's pages: each model's steps start again at step 1. If Brickability cannot tell from the booklet names which booklets belong to which model, it asks which booklet to build instead.

### Sets with several booklets

If the set has more than one booklet, Brickability asks what you want to convert: one booklet, or all of them. Some sets, such as a family tree, have several booklets so that more than one person can build at once.

- **One booklet:** choose it from the list. That booklet gets its own text and its own file, such as `Family Tree main build booklet 2.html`, with its own sorting guide and organizer suggestion.
- **All booklets in one file:** choose the last item, such as "All 2 booklets, in one file". Everything goes into one file, such as `Water Lilies main build all booklets.html`. Each booklet begins with a heading such as "Start of booklet 1 of 2" and ends with "End of booklet 1 of 2", and the sorting guide and organizers are for the whole set. The description and light kit questions come when the conversion ends.

On Windows, choosing all booklets starts converting at once: after Save As, Brickability downloads every booklet, says how many pages they have together, and converts them all, one after another, saying "Start of booklet 1 of 2" as it begins each booklet and "End of booklet 1 of 2" when it finishes it. The **Instruction files** list is hidden, as there is nothing left to choose; the Convert button becomes **Convert all booklets to text** (Alt+C), to carry on after you stop. On Android, the button becomes **Convert all booklets**.

Brickset sometimes lists the same booklets twice, in two printings with the same pages (such as V29 and V39 for Water Lilies). Brickability shows and converts each booklet only once, so you never pay to convert the same pages twice; a printing you already converted is the one kept.

**Booklets in other languages.** Some sets, such as LEGO Ideas sets, come with extra booklets translated into other languages, named with a language code such as `21368_DE_BI_Build_Translate` (DE for German, ES for Spanish, ZHSI for Simplified Chinese). Brickability shows only the booklets in your language: the language Windows is set to on Windows, or your phone's language on Android. The main building booklet has no language code and is always shown. If your language is English, or one LEGO has no booklet for, only the main English booklets are shown. When booklets are left out, Brickability says which languages. Snoopy (21368), for example, shows its one building booklet instead of six files. The program itself still speaks English.

### Set description and box art

Brickability asks whether you want to hear a description of the set. Choose **No** and nothing is made. Choose **Yes** and, after a few seconds, the description opens:

- **From the booklet:** what the finished model is, its main parts, anything that moves or opens, the characters, the main colors, and a short summary of any story or designer notes. This comes from the booklet's cover and first pages.
- **The box art:** what the set's main picture on Brickset shows, usually the front of the box, and the words printed on it.

Both describe every minifigure that comes with the set, one at a time: its hair or hat, its face and expression, the printing on its torso and legs, its colors and what it holds. When you have a Rebrickable key, Brickability first gets the set's list of minifigures from Rebrickable, so each one is named and none is missed, even one not shown on the box or the first pages.

The description is also kept at the top of the instructions. Each description is made once by the AI service in Keys and settings and saved, so reading it again costs nothing. On Windows, **Set description and box art** (Alt+B) opens it at any time; on Android, **Set description** on the set's screen.

### Light kits

Light kits from other companies, such as Brick Bling or Briksmax, add lights to a set. When you open a set, Brickability asks: "Do you have an optional light kit for this set?" Choose **No** and nothing about light kits is added; you are not asked again for that set. Choose **Yes**, then pick the brand from the list, or type it if it is not listed. Next, Brickability asks whether that kit comes in more than one model, such as a standard kit and one upgraded with music, sound or a remote control. If it does, pick your model from the list, or type it. Brickability can then open a web search for that brand, model and set in your web browser, to help you find the instructions. Then choose the kit's installation instructions: a PDF file, or a web link to one, often found on the maker's website or in your order email. When one PDF covers several models, only the steps for your model are kept.

The kit's own instructions are saved in their own file next to the set's files, in the same format as the set's, for example `Family Tree light kit Briksmax, with music and sound model.html`.

Brickability converts the kit's pages to text, like a booklet. The light steps come only from the kit's own instructions, in the kit's order and at the times the kit gives; nothing is added or left out. Each light step lands where the kit says it belongs:

- Steps the kit says to do during the build go right after the set step they follow, each starting with "Light kit".
- Safety notes to read first go at the top of the file.
- Steps done on the finished model go in a light kit section at the end. A step meant for a set page not converted yet waits there until that page is converted.

For a set with several booklets, the end section is in the last booklet's file. Use the **Light kit** button (Alt+L on Windows) later to convert more pages, change the kit, or remove it.

## Converting a booklet

### Web page or printable text

Before each conversion, Brickability asks **"Convert the instructions to a web page, or to printable text?"** with two choices: **Web page** and **Printable text** (on Windows, Alt+W and Alt+P). A web page has headings to move between and display settings for text size and color. Printable text is a plain text file (`.txt`) with the same four parts, each under its heading on its own line, and paragraphs not broken into short lines, so a printer or braille embosser wraps them to its line width. The one you chose last time is selected. A build saved in both formats has both files side by side.

### Choosing where the file goes

**On Windows:** choose a booklet in **Instruction files**, then press Enter. The first time you convert a booklet, Brickability shows a **Save As** dialog, as Word does: choose the folder and type or keep the file name, then choose Save. It suggests a name that says which instructions it holds, in the folder you used last time. If you choose Cancel, the text stays in Brickability and is not saved to a file until you choose **Save**. Then type the pages to convert, such as `1-20`, or type `all`.

**On Android:** choose **Convert selected file**. You choose a folder, and each file goes there, named by what it holds, such as "Lion Knights' Castle main build booklet 1.html". You are asked before a build's first conversion, and every time you choose **Save**; later conversions update the same file without asking. Before the pages are sent, a question says what it costs and which pages.

On both, the suggested names say which instructions a file holds: for example `Orange Cat main build.html`, `Orange Cat alternate model 2, Lizard.html` for a Creator 3 in 1 model, or `Family Tree main build booklet 2.html` for one booklet of several. Printable text ends in `.txt` instead.

### While it converts

Each page of the booklet is sent to your AI service, about 10 seconds a page. Brickability speaks its progress through your screen reader as it works.

- **On Windows**, you can minimize Brickability or use another program meanwhile: the progress is still spoken. NVDA and JAWS say it as usual; with Narrator, which only reads the window in front, or with no screen reader, the Windows voice says it.
- **On Android**, it keeps going when the screen locks or you use another app, with a notification.

While pages are converting, a **Stop conversion** button appears (on Windows, Alt+T, next to the Convert button); choose it at any time. It finishes the page it is on and stops. Stopping starts the conversion over: the pages it converted are not kept, so converting again starts from the first page you asked for. On Windows, closing Brickability while it converts counts as stopping. When converting all booklets, the booklets already finished are kept; only the one being converted starts over. A problem such as a service's daily limit is different: then the finished pages are kept, and converting again goes on from where it stopped.

While a page waits, the status says which page, which AI service it was sent to, and how long Brickability has waited for the answer. Every minute that one page or download takes, "Still converting page 5 of 40, 2 minutes so far" is spoken.

When it finishes, the text is saved to the file you chose, and updated there each time more pages are converted.

- **On Windows**, the text is also in **Parts list and building instructions as text**. The **Save** button always shows Save As, offering the file you used before; Cancel there saves nothing.
- **On Android**, **Read instructions** shows the text one paragraph at a time. Bags, steps and parts are headings, so TalkBack's heading navigation jumps between them. From version 1.5.0 you can also move through it by voice: see [Voice commands on Android](#voice-commands-on-android). **Save** asks for a folder; if the booklet is not converted yet, it asks whether to convert it now. **Share** sends the files to any app you choose, such as email or a braille notetaker app.

### Several sets at once

**On Windows**, choose **Another set in a new window** (Ctrl+N). Each window has its own set, its own conversion and its own Stop conversion button, and its title names its set; move between the windows with Alt+Tab. While more than one window is open, progress is spoken with the set's name first, such as "Orange Cat: Page 5 done". Closing a window that is still converting asks first; its finished pages are kept.

**On Android**, several sets can convert at the same time, each with its own notification.

On both, the same set is never converted twice at once, so no page is paid for twice. With Google's free Gemini service, two conversions at once reach its per-minute limit sooner.

## The saved files

A web page opens in any web browser. Every file has the same four parts, and on a web page each is a heading: **About this set**, **Sorting guide**, **Building instructions** and **Missing pieces**. Booklets, bags, stickers and steps have their own headings under those, so a screen reader's heading keys (H, or 1 to 5 for each level) jump straight to the next bag or step.

### Display settings

At the top of every web page, **Display settings** change the text size (up to 300 percent), the text color (such as yellow or white) and dark mode (light text on black), or follow the system's own dark mode: **Match Windows** on Windows, **Match the phone** on Android. Your web browser remembers what you choose for every Brickability page. **Use Brickability's display settings** on a page goes back to the choices in Keys and settings.

- **On Windows**, a page opens with the choices in **Keys and settings** (Text size, Text color and Dark mode in saved pages); changing them there also updates the pages already saved.
- **On Android**, in Keys and settings, under **Saved pages**, choose what your pages open with.

### The sorting guide

The sorting guide first suggests bead organizers from The Beadery: which size and how many, for the whole set at once and for one bag at a time, based on the number of pieces, how many kinds there are and how big they are. Each kind of piece gets its own compartment. It says when more than one organizer is needed.

The organizers it plans with are The Beadery's: small is the 12 Compartment Small Bead Keeper Box (model 2173, 7.5 by 5.25 by 1.625 inches), medium the 18 Compartment Organizer Box (model 2182, 10.75 by 6.625 by 1.75 inches) and large the 32 Compartment Large Bead Keeper Box (model 2176, 13.75 by 8.625 by 1.375 inches). The Beadery lists only each box's outside size, so Brickability plans on compartments of roughly 1.5 by 2 inches, which hold a piece up to about 5 by 6 studs (a long thin piece can lie corner to corner). The small organizer's compartments can be taken out: pieces too big for a compartment go in a small organizer with its compartments taken out, which holds pieces up to about 15 by 22 studs, and the guide says which pieces those are. Anything bigger is kept on a tray.

Bag by bag, in bag number order, it lists the pieces by color, then by shape, then by length. It then goes through the bag's steps in order.

On Android, from version 1.5.0, "next sorting step" goes through the guide by voice, a bag's sorting first and then each of its steps: see [Voice commands on Android](#voice-commands-on-android).

### How to read the text

- Sizes are in studs, as two numbers. A brick 2 by 4 is 2 studs by 4 studs.
- A plate is one third the height of a brick. A tile is flat on top, with no studs.
- The front is the side that faces you in the booklet's first picture. Left and right are as you look at the front. The text says when the model is turned over.
- The file starts with the set name, then the sorting guide, then the parts list, then the building steps.
- Steps are grouped under bag headings that match the numbered bags in the box.
- The sorting guide counts only the pages converted so far. Convert the whole booklet for a complete guide.
- Each step starts with a line "Parts for this step:" giving the count, color and name of each part.
- A line starting with **Unsure:** marks something the converter could not tell from the picture. Check the parts list for a piece of that shape.

The converter reads pictures, and it sometimes names a part wrongly, about once in every five steps. If a step names a part you don't have, look in the parts list for a piece of the same shape and size.

### Missing pieces

The file ends with **Missing pieces**, so you can ask LEGO for a free replacement:

- how to ask online, and LEGO Customer Service's phone numbers and hours (United States);
- each bag's pieces, from the pages converted so far, with LEGO's piece number for each and the steps that use it;
- every piece in the set, in piece number order, then the spare pieces LEGO packs extra.

The piece numbers come from the Rebrickable parts list, so they need a Rebrickable key. An alternate build is a fan design, so LEGO won't replace pieces for it, but the piece numbers still help when buying pieces. For another brand's set, it says how to ask that brand instead, and lists the pieces by bag without piece numbers.

### Stickers

When a step uses a sticker, the text has a line starting with **Sticker**. It gives the sticker's number from the booklet, what it shows (its picture, colors and any words, spelled out), which part and which face it goes on, where on that face, and which way up. The file also lists every sticker near the top. To check a sticker with the camera, see "Checking a sticker" under "Piece scanner".

## Piece scanner

The Piece scanner says a piece's color, its size and, when the parts list knows it, its name. It finds the step that uses a piece of that size and color and reads where it goes. Load a set and convert its booklet first, so the scanner knows the steps. Without steps it still tells color and size.

Directions are given as you sit in front of the sheet: the top of the camera's picture is away from you, the bottom is toward you.

### Piece scanner on Windows: a webcam above the sheet

You need a webcam that can look straight down at a sheet of plain paper, for example on a stand or a stack of books, and steady light. Use white paper for colored and dark pieces. For white or light gray pieces, use a dark sheet and calibrate the background again.

1. Choose **Piece scanner (webcam)**. The camera opens and the scanner reminds you to put a sheet of plain white paper flat under the camera. It looks at the camera's picture and tells you what to fix, in your own directions, until the paper fills the view, then says "The paper is in place." For example: "The paper does not reach the left edge of the camera's view. Slide the paper to your left", "The camera sees past the paper on both sides. Lower the camera closer to the paper", or "The picture is too dark. Turn on a lamp". It checks again about once a second while you adjust, says each new direction, and stops after about 45 seconds if it is still not right.
2. Once: with the sheet empty, choose **Calibrate background**. Then put one 2 by 4 brick or plate on the sheet and choose **Calibrate size**. Both are remembered. Calibrate again if you move the camera, the sheet or the lamp. Neither is done from a picture that is not right: you hear what to fix instead.
3. Put one piece on the sheet and press Enter. If the scanner cannot see the piece well enough, it says what to do instead of guessing, and keeps guiding you, like a phone camera's guided frame. When it is right, it says "That is right. Hold still while I scan." and scans on its own. It might say:
   - "Part of the piece is outside the picture, at the left edge. Slide the piece to your right, toward the middle of the sheet."
   - "The piece is blurry. Hold the piece and the camera still. If it stays blurry, the camera may be too close to focus: raise it a little, then calibrate size again."
   - "I cannot find a piece." A white or light gray piece cannot be seen on white paper: use a dark sheet, and calibrate the background again.
4. **Next step**, **Previous step** and **Repeat step** read the steps. Scanning a piece from a later step moves to that step.

The scanner speaks through your screen reader. If none is running, it uses the Windows voice.

### Piece scanner on Android: the phone above the sheet

From a set, choose **Piece scanner**. Put the sheet of paper on the table, lay one piece in the middle, and hold your camera above it, pointing down, so it sees the whole sheet. The first time, choose **Allow camera** if the phone asks. There is no calibration: the phone finds the Letter sheet in each picture and measures against it.

- **Scan piece**: the phone says the piece's color and size, which step uses it and where it goes. If the picture isn't right, it says what to fix, such as "Move the camera to your left", "Bring the camera closer to the sheet", "Lower your camera on the left side" or "Hold still", checks again every second, and scans by itself when the picture is right. From version 1.4.0 it also says when the sheet itself is in place.
- **Previous step**, **Next step** and **Repeat step** move through the steps. From version 1.5.0, with **Voice commands** on, say "next piece step", "previous piece step", "repeat piece step" or "first piece step" instead: see [Voice commands on Android](#voice-commands-on-android).

When the picture is right, every Android scanner tells you three ways: it says so, it vibrates twice, and, from version 1.4.0, it flashes a thick yellow frame around the screen with a large In position sign in black on yellow, for anyone with some sight. The sign flashes 3 times, slower than 3 flashes a second, then stays on for a second. TalkBack skips it, since you already hear the sentence, and it never blocks a button.

From version 1.1.0, if your phone has a light (most do, beside the camera), you don't need a lamp in a dim room. When the room has been dim for a few seconds, the phone turns on its own light, and it stays on until you leave the camera screen. From version 1.4.0 it says "It is dark, so I turned on the light." when it does. A hand passing over the camera doesn't turn it on. On Android 15 and later, the light also brightens for each scan, like a camera's flash, then dims again. The camera focuses on its own, and on the middle of the sheet just before each scan. The light also comes on for the box and points scanners and the assembled figure check, but not when reading the code from a computer screen to move your keys, where it would glare on the screen. The scanners always use the camera on the back of the phone.

In Keys and settings, under Piece scanner, **Keep giving directions for** sets how long the camera screens keep giving directions (45 seconds by default, up to no time limit). If Android's "Time to take action" (Settings, Accessibility, Timing controls) is longer, the longer one is used. **Vibrate when the picture is right** turns the vibration off.

### Voice commands on Android

From version 1.5.0, you can sort and build hands free, with the pieces in your hands. Turn on **Voice commands** in **Read instructions** or in the **Piece scanner**: it is one switch, so turning it on in one place turns it on in both, and it stays as you leave it. The first time, the phone asks to use the microphone. Say each command on its own, with nothing before or after it.

| Where | Say | What it does |
|---|---|---|
| Read instructions | "next building step", "previous building step", "repeat building step" or "first building step" | Says a building step, with its parts and what to do, and the bag when the step starts one. The page moves to it. |
| Read instructions | "next sorting step", "previous sorting step", "repeat sorting step" or "first sorting step" | Goes through the sorting guide: each bag's pieces by color, shape and length, then each of its steps with the pieces it needs. |
| Piece scanner | "next piece step", "previous piece step", "repeat piece step" or "first piece step" | Does what **Next step**, **Previous step** and **Repeat step** do; "first piece step" goes back to step 1. |

- The first command says the first step. At either end, the phone says it is the first or last step.
- Sorting and building each keep their own place, so you can check a sorting step and go back to building where you were.
- Brickability remembers where you were in the instructions: the next time you open them, the page opens at your building step (or your sorting step, if you have only sorted), and the commands go on from there. With Voice commands on, it says to say "repeat building step" to hear where you were.
- The phone listens only while that screen is open; locking the phone stops it, and it starts again when you come back. The phone reading a step aloud, with TalkBack or its own voice, never counts as a command.
- Where the phone has its own speech recognition (Android 12 and later, usually), what you say stays on the phone; otherwise the phone's speech service may use the internet. On some phones, a short sound plays each time the phone starts listening again.

### What it can and cannot tell

It measures the piece from above, so it knows 2 by 2 from 2 by 4, but not a brick from a plate of the same size. The parts list usually settles that. Round and odd-shaped pieces are measured by the box around them. Colors that are close, such as dark gray and black, can be mixed up in poor light. Colors used in the set are preferred, which helps a lot. If the color does not look like any LEGO color in your light, it says so and suggests a brighter, white light.

### Checking a sticker

1. In the Piece scanner, choose **Next sticker** (Alt+X on Windows) to hear the sticker for the current step described; each press after goes to the next one. Scanning a piece from a step that has a sticker also tells you.
2. Put the sticker on, then lay the piece under the camera, sticker side up, with the part's front toward you and square to the sheet.
3. Choose **Check sticker** (Alt+K on Windows). The scanner measures where the sticker is and whether it is straight, and says, for example, "Move the sticker about 2 millimeters to your left" or "Turn it slightly clockwise".
4. To tell whether it is the right sticker and the right way up, the camera picture is sent, beside the booklet page that shows the sticker, to the AI service chosen in Keys and settings. It answers, for example, "Turn the sticker 180 degrees". Each check is one request to that service. Without a key, the scanner still checks position and straightness.

## Minifigure scanner

Choose **Minifigure scanner** (Alt+F on Windows), any time; it needs no set loaded. It asks "What do you want to scan?" with a choice for each:

- **Scan a sealed minifigure** (Alt+S on Windows): say which figure is inside a sealed box, from the code on its bottom.
- **Scan an assembled minifigure** (Alt+A on Windows): check a figure you have put together for parts on backwards or sideways.

On Windows, Cancel or Escape goes back.

### Scanning a sealed minifigure

Collectible Minifigures come in sealed boxes, so you can't tell which figure is inside. Since Series 25 (2024), most boxes have a small square code on the bottom, right next to the shop barcode (UPC), that says which figure it is. The **Minifigure box scanner** reads that code with the camera. Reading codes never uses your AI service.

1. Choose **Minifigure scanner**, then **Scan a sealed minifigure**. The camera opens.
2. Put a sealed box on the table, **bottom side up**. On Windows, put it on the sheet under the webcam and hold it still; on Android, hold your camera above it, pointing down. Brickability says the figure as soon as it reads the code, for example "Inside this box: Vampire Knight. Series 25 (71045)." From version 1.4.0, Android says "Scanned." first, vibrates and flashes the In position sign, for every code it reads. Each box is said once while it stays in view; take it away and put the next one down. **Read code** (Enter on Windows) reads it again.
3. Brickability reads only the small square code. It never reads the shop barcode, which is the same on every box and so never says which figure is inside. Until it reads the code, it tells you how to move. On Windows you move the box under the webcam, for example "Part of the box is past the left edge of the picture. Move the box to your right, a little at a time." On Android you move the phone above the box, for example "Move the camera toward you, so the box is in the middle of the picture.", "Move the camera closer to the box.", "Move the camera further away from the box." or "Lower your camera on the left side." When the box is in the middle but no code shows, it says to turn the box so its bottom faces the camera. Left and right are as you face the box, and "away from you" is toward the far edge of the picture. The phone finds the box best on a plain light surface, such as a sheet of white paper; on a dark or busy table it says only whether the light is right and which side of your camera to lower. Each direction is said once the box or the phone has stopped moving, and again every few seconds while it still applies; "I cannot see a box" is said only once, so it stays quiet between boxes. **Read code** (Enter on Windows) says it at once. It looks at each part of the picture enlarged, so a small code can be read, which takes a second or two. The scanner asks the camera for its sharpest picture, so the square code has as much detail as possible.

LEGO does not publish what the codes mean. Fans work them out for each new series, and the codes differ by factory: boxes sold in the Americas are made in Mexico, and boxes sold in Europe are made in the Czech Republic. Brickability knows the codes for **Series 25 to 29** (71045, 71046, 71048, 71051 and 71052), the **Shrek series** (71053), the **Dungeons & Dragons series** (71047), **F1 Race Cars** (71049), **Spider-Man: Across the Spider-Verse** (71050) and **Mighty Machines Series 1** (42233), from both factories, for boxes sold in North America and in the UK and Europe. They come from fan code lists and from [L-Scan](https://github.com/le0pard/lego-scanner), a free minifigure scanner by Oleksii Vasyliev (MIT License); where they overlap, they agree. LEGO can change the codes for a new batch of boxes. For any other code it says the code's digits and, when the code is close to a known one, which series it is probably from. Then:

- **Teach code** (Alt+T on Windows): after you open the box, choose the series and the figure that was inside, or type them. Brickability remembers that code, and other boxes with the same code, from the same factory, hold the same figure.
- **Import code list** (Alt+I on Windows): add a list of codes from a text or CSV file, such as one a friend or a fan site made for a new series. Each line needs a 7-digit code and the figure's name, such as `6471965, Film Noir Detective`. A line such as `Series 27 (71048)` names the series for the lines after it.

Some early boxes have a smaller code that does not say which figure is inside; Brickability tells you when it reads one of those. Older series in plastic bags (Series 1 to 24) are not supported.

### Scanning an assembled minifigure

It is easy to put a head, hairpiece or legs on backwards by feel. Choose **Minifigure scanner**, then **Scan an assembled minifigure**. The **Assembled minifigure check** opens with the camera on, and tells you which parts are on backwards or sideways, and how to fix each one, the way the sticker check does for stickers:

1. Lay the finished figure **on its back** in the middle of the sheet, front up toward the camera, with its **head away from you**. On Android, hold your camera above it, pointing down.
2. Choose **Check assembled figure** (Alt+B or Enter on Windows) and hold still. On Android, it first guides you until the picture is right, then says "That is right." and checks. After a few seconds you hear, for example, "2 parts need fixing: the head and the hair. The face is on the back of the head. Turn the head 180 degrees. The ponytail is at the side. Turn the hair a quarter turn so the fringe is above the face." or "The figure looks right."
3. Fix what it says, then check again.

It also says the expression of the face that shows, such as "The face showing: Scared, with wide eyes and an open mouth." Many heads have a second face printed on the back. When the check can see one, or knows the figure has one, it says that one too, such as "The other side of the head: A calm smile. To show that face instead, turn the head 180 degrees; the hair or hat stays as it is." A second face is never called wrong: you choose which face to show.

If you scanned the sealed box first, the check is told which figure it is, which helps with figures whose front and back look alike. Each check sends one photo to your AI service, so it costs one AI request and needs a key in Keys and settings. If the camera is covered, the room is too dark, or the paper doesn't fill the view, you are told what to fix first, and no request is sent.

## Insiders points scanner

Some sets have a square code in the paper building booklet that is worth LEGO Insiders points. Choose **Insiders points scanner** (Alt+O on Windows) from the first screen or main window; it is separate from the minifigure scanner and needs no set loaded. Hold the booklet page with the code under the webcam, or hold your camera above it, pointing down. On Android, from version 1.4.0, it tells you how to move the camera until it reads the code, such as "Bring the camera closer to the page" or "Lower your camera on the left side", then vibrates and flashes the In position sign. Brickability reads the code on its own and says where its link goes, once while the page stays in view. When it is a LEGO link, choose **Open link** (Alt+L on Windows) to open it in your web browser, sign in to your LEGO account there if you are not already, and claim the points on LEGO's own page. Brickability never asks for your LEGO password and does not sign in for you: LEGO has no way for other programs to add points. A link to any other website is opened only after you say yes. If a code holds no link, Brickability reads out what it says. **Read code** (Alt+R on Windows) reads once more on demand.

## Costs

Brickset and Rebrickable are free. Each booklet page is one request to your AI service, and pages already converted are never sent again. An All brands search, a set description, a 3 in 1 model's name, a sticker's way-up check and an assembled figure check are one request each, made only when you ask. Reading minifigure box codes and Insiders points codes never uses your AI service.

## Keyboard and screen reader

### Keyboard shortcuts on Windows

Each control has a shortcut letter: press Alt with the letter.

| Control | Keys |
|---|---|
| Brand (LEGO, Brickcraft, COBI, KRE-O, Lumibricks, MEGA or All brands) | Alt+R |
| Set name or number | Alt+N |
| Search | Alt+S |
| Matching sets list | Alt+M |
| Get details | Alt+D |
| Instruction files list | Alt+I |
| Convert selected file | Alt+C |
| Stop conversion (only while converting) | Alt+T |
| Parts list and building instructions text | Alt+P |
| Status | Alt+U |
| Save file | Alt+V |
| Another set in a new window | Alt+W, or Ctrl+N |
| Piece scanner | Alt+A |
| Minifigure scanner | Alt+F |
| Insiders points scanner | Alt+O |
| Light kit | Alt+L |
| Set description and box art | Alt+B |
| Keys and settings | Alt+K |
| Exit | Alt+X |

In the Piece scanner: Scan piece Alt+S (or Enter), Repeat step Alt+R, Previous step Alt+P, Next step Alt+N, Check sticker Alt+K, Next sticker Alt+X, Calibrate background Alt+B, Calibrate size Alt+Z, Camera number Alt+M, Open camera Alt+O, Scanner result Alt+T, Close Escape.

In Keys and settings: Show settings for my phone Alt+S, Save keys file for my phone Alt+F (both shown once a key is saved), Log detail Alt+D.

Choosing a minifigure scan: Scan a sealed minifigure Alt+S (or Enter), Scan an assembled minifigure Alt+A, Cancel Escape.

In the Minifigure box scanner: Read code Alt+R (or Enter), Teach code Alt+T, Import code list Alt+I, Camera number Alt+M, Open camera Alt+O, Result Alt+U, Close Escape.

In the Insiders points scanner: Open link Alt+L (or Enter), Read code Alt+R, Camera number Alt+M, Open camera Alt+O, Result Alt+U, Close Escape.

In the Assembled minifigure check: Check assembled figure Alt+B (or Enter), Camera number Alt+M, Open camera Alt+O, Result Alt+U, Close Escape.

### TalkBack on Android

Every screen has a title that TalkBack reads, and every button and choice has a name. Bags, steps and parts in **Read instructions** are headings, so TalkBack's heading navigation jumps between them. Results and progress are read by TalkBack as they change; with no screen reader, the phone says the camera's results in its own voice.

### Accessibility on both

- Brickability never sends you to the picture booklet. Everything is given as text.
- Nothing depends on seeing the screen: not the camera's picture, a color, a position or an icon. Colors are given in words.
- In **Keys and settings**, only the boxes for the chosen converter are shown on Windows, and changing the converter is announced.
- On Windows, every control is a standard Windows control, so NVDA, JAWS and Narrator read it directly. Each control's visible label comes just before it and is its name. Long operations speak their progress through the running screen reader with [Prism, a screen reader speech library](https://pypi.org/project/prismatoid/). When a braille display is connected, the screen reader shows the messages there too. While Brickability is minimized or behind another program, progress is still spoken: through NVDA or JAWS, or through the Windows voice with Narrator or with no screen reader. While Brickability is in front with no screen reader running, nothing is spoken; the **Status** box always shows the latest message.

## Where things are stored

### Where things are stored on Windows

Brickability keeps its own files in `%LOCALAPPDATA%\Brickability` (AppData, Local), on this computer only. OneDrive and other sync programs leave that folder alone, so they cannot change or remove a file while Brickability is using it. Versions before 5.2.0 kept them in `Documents\Brickability`. The first time a newer version starts, it moves its own files from there, and from `Documents\BrickAssist` (its name before it was called Brickability), so pages you already converted are kept and never paid for twice. Each file is copied and checked before the old one is deleted. Files you saved into `Documents\Brickability` yourself stay there; the folder is deleted once it is empty. Anything that could not be moved, such as a file another program had open, is tried again the next time Brickability starts. Keys you saved under the old name are found and copied to the new name, so you don't need to enter them again.

| What | Where |
|---|---|
| API keys | **Windows Credential Manager**, one entry for each key, named for example `Brickability/ollama_key`. Only your Windows account can read them. To see or remove them, open Control Panel, then Credential Manager, then Windows Credentials. |
| Other settings: converter and model names | `%LOCALAPPDATA%\Brickability\settings.json`. This file never holds keys. |
| Saved text, parts list and steps | Wherever you choose in the Save As dialog (shown the first time you convert a booklet, and each time you choose Save). Nothing is saved if you choose Cancel. The suggested names say what a file holds: `<set name> main build.html`, such as `Orange Cat main build.html`. For a set with several booklets, one file for each: `<set name> main build booklet <N>.html`, or, if you chose all booklets in one file, `<set name> main build all booklets.html`. For a Creator 3 in 1 set, one file for each model: `<set name> main build.html` for model 1 and `<set name> alternate model <N>, <model name>.html` for the others. For an alternate build: `<name> alternate build of <set name>.html`. Files saved by earlier versions keep their old names and stay in `Documents\Brickability`, such as `11511-1_details.txt` |
| The file chosen in Save As for each set's text | `%LOCALAPPDATA%\Brickability\saved_files.json` |
| Downloaded booklets | `%LOCALAPPDATA%\Brickability\instructions\<set number>_<booklet>.pdf` |
| Converted pages, kept so a problem such as a daily limit loses nothing. A stopped conversion's pages are removed | `%LOCALAPPDATA%\Brickability\instructions\<set number>_<booklet>_text_<version>\page_NNN.txt` |
| Saved web searches for All brands, kept 30 days | `%LOCALAPPDATA%\Brickability\brand searches\` |
| Self-test report | `%LOCALAPPDATA%\Brickability\self-test.txt` |
| Log, for tracing slow or stuck work | `%LOCALAPPDATA%\Brickability\logs\brickability.log` |
| Set and box art descriptions | `%LOCALAPPDATA%\Brickability\descriptions\` |
| Light kits: your answer for each set, the kit's PDF, and its converted pages | `%LOCALAPPDATA%\Brickability\lightkits\` |
| Piece scanner: empty-sheet picture | `%LOCALAPPDATA%\Brickability\scanner_background.png`; camera number and size calibration are in `settings.json` |
| Minifigure box codes you taught or imported | `%LOCALAPPDATA%\Brickability\minifig_codes.json` |

To open the folder, press Windows key and R, type `%LOCALAPPDATA%\Brickability`, and press Enter.

Older versions of Brickability saved keys in `settings.json`. The first time a newer version starts, it moves those keys into Credential Manager and removes them from the file.

To remove Brickability completely, uninstall it (see "Installing"), delete the `%LOCALAPPDATA%\Brickability` folder, then remove the `Brickability/...` entries from Credential Manager.

### Where things are stored on Android

Your files go to the folder you chose when Save asked, one folder per build, named by what each holds. Nothing goes to a shared folder on your behalf. Keys are kept encrypted on the phone and never written to a file. Downloaded booklets, converted pages, descriptions, settings and your place in the instructions are kept inside the app, so uninstalling Brickability removes them; the files you saved to your own folder stay.

## Settings, checks and the log

**Log detail** in **Keys and settings** (Alt+D there on Windows) sets how much Brickability's log writes, for tracing slow or stuck work: **Problems only** (errors, and slow or stuck work), **Normal** (also how long each page, request and download took; the default), or **Detailed** (every step, for tracing a problem). A change takes effect as soon as you save. The log records how long each page, each request to the AI service, each download and each task took, every retry and why, and the token counts the service reports. It never holds your API keys or the text of the pages. Send the log when you report a problem.

**On Windows**, the log is `%LOCALAPPDATA%\Brickability\logs\brickability.log`. When a page or download takes longer than 90 seconds, or the window stops answering for 15 seconds, the log shows exactly where Brickability is waiting. To check every part of Brickability, run the self-test: press Windows key and R, type the line below, and press Enter. It checks the window library, the PDF reader, screen reader speech, key storage, web access, the webcam and the box code reader, and that every installed file matches `manifest.json`, then writes a report to `%LOCALAPPDATA%\Brickability\self-test.txt`. Each line starts with OK or FAIL.

```text
"%LOCALAPPDATA%\Programs\Brickability\Brickability.exe" --self-test
```

If you installed Brickability for every user of the computer, it is in `C:\Program Files\Brickability` instead.

**On Android**, **Check setup** checks each part of the app on your phone: choose **Run checks**. **Share the log** sends a copy of the log to whoever helps you. From version 1.4.0, Keys and settings also has **Check for updates** (see Updates on Android).

## If something goes wrong

### If something goes wrong on either

**Your key was not accepted.** Open **Keys and settings** (Alt+K on Windows) and paste the key again, with no spaces before or after it. Each key box has a link to the page where you get a new key.

**A conversion stops.** Choose Convert selected file again. Finished pages are kept after a problem, so it carries on where it stopped.

**A conversion seems stuck.** While a page is converting, the status says which page, which AI service it was sent to, and how long Brickability has waited for the answer, such as "Converting page 5 of 40. Sent to Ollama, waiting for its answer. Waiting 2 minutes so far." One page can take several minutes when the service is busy: Brickability waits up to 5 minutes for an answer and asks again up to 4 times. Stop conversion stops after the current page. On Windows, press Alt+U, or Tab to Status, to read the status.

### If something goes wrong on Windows

**Windows SmartScreen says "Windows protected your PC".** Windows shows this for programs that are not signed with a paid code-signing certificate, which Brickability is not. Choose **More info**, check that the app is Brickability_Setup.exe, then choose **Run anyway**. You only need to do this once for each new installer. If your browser blocked the download, open the browser's Downloads list and choose **Keep**.

**Your antivirus program removes or blocks Brickability.exe.** Programs made with PyInstaller, as Brickability is, are sometimes flagged by mistake. Restore the file from the antivirus program's quarantine and mark it as allowed, or reinstall it.

**Brickability says a file is missing or different.** The self-test's "Update files" line checks every installed file against `manifest.json`. If it says FAIL, a file was damaged or removed, often by an antivirus program: install again with Brickability_Setup.exe. Your converted pages, settings and keys are kept.

**"Brickability is running. Close it" or the installer cannot replace the program.** Close Brickability (Alt+X), then try again.

**Nothing is spoken.** Brickability speaks through the screen reader that is running. Start NVDA, JAWS or Narrator first. The Status box (Alt+U) always shows the latest message.

**The webcam is not found.** In the scanner window, change **Camera number** (Alt+M) to 1 or 2 and choose **Open camera** (Alt+O). Close other programs that use the camera, such as Teams or Zoom. In Windows Settings, under Privacy and security, then Camera, allow desktop apps to use the camera.

### If something goes wrong on Android

**The camera screens say they can't see the sheet.** Use a sheet that stands out from the table, in good light, and bring the camera further away from the sheet until all of it is in view.

**Voice commands turned themselves off.** The phone says why: allow the microphone for Brickability (in the phone's Settings, under Apps), install the Google app if the phone has no speech recognition, or turn Voice commands off and on if recognition kept failing.

**An update does not install.** Android installs an update only over a version signed the same way. If Brickability was installed from a test build, uninstall it, then install the newest release from this page.

**Anything else.** Open Check setup, choose Run checks, then Share the log, and send both to whoever helps you.

## Checks for the tester with real sets (Android)

The Android scanner is tested on the phone with drawn pictures only. These checks need real LEGO pieces and a real table, so they are for the person testing the finished app:

1. A red 2 by 4 brick on white Letter paper, on a dark table: the phone should say a red 2 by 4 brick, and which step uses it.
2. Two pieces on the sheet at once: it should measure the bigger one and say to leave only one piece on the sheet.
3. A white piece on white paper: it should say no piece was found and suggest a dark sheet. Then the same piece on a dark sheet: it should be found.
4. A dark sheet on a light table: the sheet should be found.
5. A dim room or a colored lamp: if the color is far from every LEGO color, it should say it is not sure of the color and suggest a brighter, white light.
6. A piece turned at an angle, near the middle of the sheet: the size should be the same as when it is straight.
7. Your hand in the picture: it should say to keep your hand out of the picture.
8. Guided framing, Scan piece with the sheet cut off at each side of the picture in turn: it should say to move the camera toward that side (to your left, to your right, away from you, toward you).
9. Guided framing, tilting the phone each way: "Lower your camera at the far end" when the top is raised, and "on the left side", "on the right side" or "at the near end" for the others.
10. Guided framing with a shaking or slow hand: "Hold still" should still end in a scan, and with the default 45 seconds a careful, slow mover should finish. If not, try a longer "Keep giving directions for".
11. A real code from Brickability on Windows: hold the phone at arm's length and follow the directions until it reads the code, including while the window's code changes (every 3 minutes). Then, with both on the same Wi-Fi, say Yes on the phone: the Windows window should say your phone has the settings and close.
12. A keys file from Save keys file for my phone, imported on the phone.
13. A real wrong key typed in each box on the phone (and on Windows): saving should name the service that refused it. With your real keys, every key should work.
14. A sealed Series 25 box from each factory (Mexico for the Americas, the Czech Republic for Europe), bottom up, with your camera pointing down at it from about a hand's height: the right figure is said, once, until the box is taken away.
15. A box's bottom with the square code covered, then Read code: it should give its directions for finding a code and never read out the shop barcode's digits. The camera held far from the box, then brought closer slowly: it should say "Bring the camera closer to the box." and name the figure once the square code is close enough.
16. A dim room, then Read code: within a few seconds the light should turn on and the phone say "It is dark, so I turned on the light."; on a phone with no light, it should say the picture is too dark.
17. Teach code after opening a box whose code it did not know, then the same code again: it should name the figure.
18. Import code list with a fan list, then a box from that list.
19. A real sticker put on centered, then a little off to one side, then crooked: Check sticker should say it is right, then which way to move it and about how far, then which way to turn it.
20. A sticker put on the wrong way up, with an AI key set: Check sticker should say to turn it.
21. The same checks with no AI key: the place and the straightness should still be said, with the sentence that the way up cannot be checked.
22. A light sticker on a light piece, such as a white sticker on a light gray tile: it should still be found, or say it cannot see a sticker.
23. An assembled minifigure with its head turned around, then one with a second face printed on the back of its head: the check should say to turn the head 180 degrees, then name both faces without calling the second one wrong.
24. Two sets converting at once: both notifications, each named by its set, and both sets' pages kept.
25. A saved web page opened in the phone's browser, with each Display setting and with TalkBack: the four headings, the heading for each step, and the settings remembered.
26. A slow conversion: the waiting status, and "Still converting" said each minute; then Share the log from Check setup.
27. With TalkBack on, scan the same piece twice: the second result should be said again. With a braille display, the result should show no stray cell at its end.
28. With TalkBack on, open Brickability: it should say "Brickability" once, then "Find a set".
29. With TalkBack on, refuse the camera for good, then open the Piece scanner: the intro and why the camera is needed are said once, and focus is on Allow camera.
30. With TalkBack on, each group of choices in Keys and settings, and a question with a list of choices: the group's name should be said once, as you move into its choices.
31. A slow sticker check: the screen shows how long it has waited, without saying it.
32. A saved web page in the phone's browser with TalkBack: the headings list should read in order with no level skipped, each bag's heading saying which part it is in; following a link in "Parts of this page" should move to that part; choosing Yellow text on the light page should say it is hard to read there and keep the usual color.
33. A real paper building booklet with an Insiders points code: the phone should say it is a LEGO link and name the site; Open link should open LEGO's page in the browser, where you sign in and claim the points.
34. Each brand's set opened from its list, with real web access, should download and convert:
    - a Brickcraft set;
    - a COBI set, whose page pictures should become one PDF;
    - a KRE-O set;
    - a Lumibricks set with two booklets, asking which booklet;
    - a MEGA set by its product code. A wrong MEGA code should say there are no instructions at that address.
35. A set that is not listed: download its PDF from the brand's page in the browser and choose it as a file. Then another set, typing its PDF's link. Both should convert.
36. All brands with a set name you don't know the brand of: the findings should read well with TalkBack, and the sets found should open.
37. Printable text, sent to a braille embosser or printed: the headings on their own lines, the paragraphs wrapped by the printer.
38. Each scanner, when the picture comes right (the sheet, a piece, a sticker, an assembled figure, a box code, a points code): the sentence, two vibrations, and, with a sighted helper, the yellow In position sign flashing 3 times, then staying a second.
39. Updates, from 1.4.0 on, when a newer release is out: the dialog when Brickability opens, with what is new; Later, then opening again (not asked); Check for updates (asked); Update now, Android's install question, and Brickability opening at the new version with your keys kept.
40. The app's icon: TalkBack should say Brickability on it, on the home screen and in the app list. With a sighted helper: it should show the whole Brickability logo on blue, with nothing cut off, whether the launcher rounds the corners or makes circles.
41. Voice commands in the Piece scanner, from 1.5.0, with TalkBack on and then off: turn on **Voice commands** and allow the microphone. Saying "next piece step", "previous piece step" and "repeat piece step" should each say the right step, also while the phone is still reading a step. The phone reading a step aloud should never move to another step by itself. Locking the phone should stop the listening; it should start again when you come back.
42. Voice commands in Read instructions for a converted set: "next building step" should say step 1 with its bag, and the page should move to it; "next sorting step" should say bag 1's pieces by color; "repeat building step" should then say step 1 again. "next piece step" should do nothing there. Go back, then open Read instructions again: the page should open at step 1, and "next building step" should say step 2.

Things that need no LEGO, but do need a phone and a person: choosing a folder when Save asks, and checking that the files appear there with their build names.
