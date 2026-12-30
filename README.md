# Mono Glyph

English | [日本語](README.ja.md)

Turn photos into ASCII art in your browser, with kanji, kana, Braille, or your own text. Tone controls work like the ones in a photo editor.

**[Open Mono Glyph](https://hugesesame.github.io/mono-glyph/)**

It opens in your browser. There is nothing to install and no account to create.

![A torii gate at sunset drawn in kanji, with the tone controls on the right](screenshots/editor.png)

## Features

- **Seven character sets:** Kanji, Hiragana, Katakana, Standard ASCII, Braille, Half Blocks, and Your Text.
- **Measured tones:** Each character is drawn in your device's font, measured for how much ink it uses, and sorted from light to heavy. Grays come out evenly spaced.
- **Photo-style tone controls:** Black and white points with a histogram, a tone curve with points wherever you want them, brightness, contrast, and the number of tone steps.
- **Color:** Black, white, or any background. Text can be a single color or take its colors from the photo.
- **Sizes for social posts:** X, Instagram, square, and story. Crop the photo or add margins.
- **Full screen** for the whole app or only the artwork.
- **English and Japanese** interface.

![The same scene in kanji with photo colors, Braille, hiragana, and Standard ASCII](screenshots/samples.png)

## Getting Started

1. Open [Mono Glyph](https://hugesesame.github.io/mono-glyph/) in your browser.
2. Drop a photo on the page, paste one, or click **Open Image**.
3. Pick a set under **Characters**, then adjust **Columns** for more or less detail.
4. Click **Copy Text**, **Save TXT**, or **Save PNG**.

## Adjusting Tones

When you open a photo, the black and white points are set to fit it. For a photo that is meant to be flat, such as fog, use the reset arrows next to **Black Point** and **White Point** to bring back the original tones.

The **Tone Curve** starts as a straight line. Click to add a point, drag to move it, and double-click to remove it.

## Your Text

Choose **Your Text** under **Characters** and type any words. Their characters are sorted from light to heavy and used to draw the photo. The more different characters you type, the smoother the tones.

If the text includes full-width characters, such as Japanese, everything is converted to full width so the columns line up.

## Saving

| Format | What you get |
| --- | --- |
| Copy Text, Save TXT | Plain text without color. Use a monospaced font where you paste it. |
| Save PNG | An image with color. The long side is about 3000 px, or the exact size of the format you chose. |

In the social post sizes, more columns means smaller characters. For readable kanji on Instagram, try about 60 columns.

## Full Screen

There are two ways to fill the screen:

- **The whole app:** Click **Full Screen** at the top. The controls stay visible, so you have more room to work.
- **Only the artwork:** Click the button with four corners under the artwork, or press `F`. Move the mouse to show the exit button.

Press `Esc` to leave either one. The **Full Screen** button at the top does not appear on phones, but the artwork button works there.

## Using It on Your Computer

Save a copy to use Mono Glyph without an internet connection. You don't need a GitHub account.

1. [Download the ZIP file](https://github.com/hugesesame/mono-glyph/archive/refs/heads/main.zip).
2. Unpack the ZIP file. On a Mac, double-click it. On Windows, right-click it and choose **Extract All**.
3. In the unpacked folder, double-click **index.html**. The app opens in your browser.

`index.html` is the only file the app needs. Keep it somewhere easy to find, and delete the rest if you like.

Your copy does not update itself. To get the latest version, download it again.

## Privacy

Your photos never leave your device. Everything runs in the browser, and the page's security policy blocks it from connecting to any server.

## Good to Know

- The characters chosen can differ a little between browsers and devices, because fonts are drawn differently.
- Kanji and kana need a Japanese font. Macs, iPhones, and most Windows PCs already have one.
- Tested in Chrome and in WebKit, the engine behind Safari.

## License

[MIT](LICENSE)
