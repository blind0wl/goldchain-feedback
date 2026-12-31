# Goldchain for testers

Goldchain is a World of Warcraft: Forever addon for the auction house. This is where you download it, see what changed and send feedback.

You need the key you were given. It is yours alone: please don't share or post it.

## Install

1. **Download** `Goldchain-….zip` and `Goldchain-Helper.exe` from the [latest release](../../releases/latest).
2. **Add the addon.** Close the game and unzip the zip into `World of Warcraft\_forever_\Interface\AddOns`. You should end up with `AddOns\GoldchainScan\GoldchainScan.toc`.
3. **Start Goldchain Helper.** Windows may say **Windows protected your PC**, because the program isn't signed. Choose **More info**, then **Run anyway**. Paste your key, check the WoW folder and choose **Get prices**. You can delete the download afterwards.
4. **Start the game** and open the auction house. Type `/gc` for Goldchain's own window.

The helper starts with Windows and sits by the clock, so you only do this once.

## Prices

- The helper downloads new prices by itself. The game loads them when you log in or type `/reload`.
- **Quick scan** at the auction house updates current prices on your screen straight away. It runs by itself when you open the auction house, unless the last one is under half an hour old.
- After your next `/reload` or logout, the helper sends that scan to Goldchain's server, so everyone's prices stay fresh.
- **Only Quick scans are sent:** item numbers, prices and amounts, with your realm, faction and the time. Your characters, gold, sales and everything else stay on your PC. The server notes whose key a scan came with.
- **On a shared PC,** the helper also sends Quick scans from the other WoW accounts in the same game folder, with your key.

Prices are for one realm and faction for now.

## Updates

To get an email for each new version, choose **Watch → Custom → Releases** at the top of this page. The helper also tells you when one is out. The [changelog](CHANGELOG.md) lists what changed.

To update the addon, close the game, delete the `GoldchainScan` folder in `AddOns` and unzip the new one in its place. Your settings and history are kept elsewhere and stay. For a new helper, just start the new download.

## Send feedback

Choose **Feedback** at the top of either Goldchain window, or type `/gc feedback`. Press Ctrl+C and paste the link into your browser. You need a free GitHub account.

Issues are public. Check the text and screenshots for anything you don't want to share, such as character names or your key.

## Remove the helper

Untick **Start with Windows** under **Settings** and save. Right-click the icon by the clock and choose **Quit**. Then delete the folder `%LOCALAPPDATA%\Goldchain Helper`, and **Goldchain Helper** from the Start menu (right-click it and choose **Open file location**).
