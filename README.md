# AI Lab Tycoon · Beta 1

Your rival launches Friday. Your team has finished 60% of its safety tests. Do you ship, wait, invite a few testers or cut the price of your old model?

**[Download AILabTycoon.gbc](https://github.com/shaunralston/AI-Lab-Tycoon/raw/main/AILabTycoon.gbc)** · [Report a bug or share feedback](https://github.com/shaunralston/AI-Lab-Tycoon/issues/new) · [Credits](CREDITS.md)

This is a complete three-year campaign for Game Boy Color and ModRetro Chromatic. All five labs are playable. We’ve tested the game in PyBoy and are looking for feedback from **physical Chromatic owners**. There’s no in-game autosave, so plan to finish your run in one sitting.

## 1. Get the game

Click **Download AILabTycoon.gbc** above. You can download the game without a GitHub account or invitation. If the link opens a file page, click **Download raw file** on [AILabTycoon.gbc](AILabTycoon.gbc). If you downloaded the whole repository as a ZIP, extract it first. You only need the **262,144-byte** `.gbc` file. No build tools are needed.

## 2. Choose how to play

### Chromatic with a microSD flash cartridge

Use a working **Game Boy or Game Boy Color flash cartridge** with MBC5 support. The [EverDrive-GB X7](https://krikzz.com/our-products/cartridges/edgbx7.html) is one example. This beta has not yet been verified on that specific cartridge.

1. Power off the Chromatic. Remove the cartridge and put the cartridge’s microSD card into a card reader connected to your computer.
2. Copy `AILabTycoon.gbc` to the card alongside your other games. Keep the existing system files in place. If this is a new card, follow the cartridge maker’s setup instructions first.
3. Eject the card safely and return it to the cartridge. Insert the cartridge into the powered-off Chromatic.
4. Turn on the Chromatic, open the cartridge’s game list and launch `AILabTycoon.gbc`. On a successful boot, five portraits appear before the title screen.

If the cartridge menu loads but the game is missing, check that the file ends in `.gbc` and is outside any ZIP. If the menu itself never appears, check the cartridge setup and [Chromatic basics](https://support.modretro.com/en_us/welcome-to-chromatic-using-chromatic-rJGfWxdRx).

### Chromatic Codex Edition with a writable Codex Cartridge

You’ll need the [compatible cartridge and activation code](https://openai.com/supply/product/modretro-codex-cartridge/), a USB data cable and a computer with the ModRetro Chromatic plugin in Codex.

> **Writing a cartridge erases its existing game and may erase saves. The installer makes no backup.** Use a spare writable homebrew cartridge that you are willing to erase. Keep retail cartridges out of this process.

1. Follow [ModRetro’s Codex Edition quickstart](https://support.modretro.com/en_us/chromatic-codex-edition-quickstart-guide-By1iOlcMg) to update firmware, activate Developer Mode on the computer and install the plugin. Enter any activation code only in the official updater.
2. Put `AILabTycoon.gbc` in its own local folder and open that folder in Codex. With the Chromatic powered off, insert the writable cartridge. Connect the handheld with the data cable and power it on.
3. Use the ModRetro Chromatic plugin in a new local chat. Ask it to inspect this beta before writing anything.

   > I’m testing AI Lab Tycoon Beta 1. Inspect AILabTycoon.gbc in this folder, verify its size and SHA-256 against the beta guide, and boot it in PyBoy. Identify my connected Chromatic and writable cartridge. Stop before writing.

4. Confirm the file matches the details below. If the correct device and writable cartridge are identified and you accept the data loss, ask Codex to flash that exact ROM to that cartridge. Review the [installation warning](https://developers.openai.com/blog/build-a-game-with-modretro-chromatic#deploy-to-device) before confirming. Leave the cable connected until the write reports success.
5. After success, power the Chromatic off, disconnect USB and boot from the cartridge. If a write fails or the status is unclear, stop and save the error message instead of retrying.

### Only have the handheld and a cable?

A stock USB connection by itself does not install the game. If you don’t have a compatible cartridge, you can still test the ROM in a Game Boy Color emulator such as [PyBoy](https://pyboy.dk/). Please label those reports **emulator**. A live demo streamed from a computer is also emulated.

## 3. Take the CEO chair

Press **Start** at the title, pick your lab with **Left/Right**, then press **A** to see the executive, review your brief and begin. The first decision is **Ship or Wait?**

<img src="first-decision.png" alt="The first quarterly choice offers launch now, delay 30 days, limited beta or a price cut." width="400">

| Button | During a decision |
| --- | --- |
| Up / Down | Highlight one of four options |
| B | Inspect the forecast. Press B again to return |
| A | Commit the choice or advance to the next screen |
| Left / Right | Compare all five labs by quarterly sales |
| Start | Pause and review scoring. A or B resumes |
| Select | View rankings. **While paused, Select ends your run** |

Play 12 quarters and finish with **70 points or more**, with safety and morale both at least 30. Revenue, rank, safety, morale and public impact all count. Reaching zero sales, safety or morale ends your term early. Watch for follow-ups two quarters after a decision.

## 4. Tell me what happened

Sign in to GitHub to [open an issue](https://github.com/shaunralston/AI-Lab-Tycoon/issues/new). Reports are public. I’d love to hear which decision you’d take back. For hardware tests, please include the following details.

- Chromatic edition, firmware if known, and cartridge model or emulator
- Whether the five portraits, music and title appeared correctly
- Lab, year, quarter and choices leading up to the issue
- What you expected, what happened and whether it happens again

A photo or short clip helps with screen glitches. Leave out activation codes, serial numbers and private information.

<details>
<summary>Verify the Beta 1 download</summary>

Game Boy Color only · MBC5 · 256 KiB · 262,144 bytes

SHA-256

```text
1f326ab296aa649434c0c02f22b62746e81f1b06dfb50bc3227b685c8a2c21cc
```

In the download folder, run `shasum -a 256 AILabTycoon.gbc` on macOS, `sha256sum AILabTycoon.gbc` on Linux or `Get-FileHash .\AILabTycoon.gbc -Algorithm SHA256` in Windows PowerShell. If the result differs, download the ROM again before using it.

</details>

AI Lab Tycoon is an independent work of fiction. The companies, people and hardware makers depicted do not endorse this game.
