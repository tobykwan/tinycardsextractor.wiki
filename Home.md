# Tinycards Extractor

Like many of you fellow Duolingo/Tinycards users, I'm sad to see Tinycards go.

While Duolingo has given [instructions](https://support.duolingo.com/hc/en-us/articles/360043909772) to save our decks, the result turns out to be in its raw, computer-readable-only format, with all the decks packed in one single CSV file and all cards detailed saved in a single CSV field.  (As a system adminitrator) I've written this simple script to export each individual deck into its own CSV file.  Easy for possible import to other platforms ([Memrise](https://www.memrise.com/), for example, allows bulk edit via CSV.)

## Instruction
* Follow Duolingo's instruction to obtain your personal data, which turns out to be a single 'duolingo.zip'.
* Unzip the file to find the 'decks.csv' file, save it to your preferred folder, e.g. c:\temp\duolingo
* Save the Powershell script Get-Deck.ps1 to the same folder above
* Open PowerShell (

## Remarks
* This sure also works on Mac, as you can install PowerShell6/7
