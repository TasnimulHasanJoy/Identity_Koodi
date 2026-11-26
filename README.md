# Finnish Personal Identity Code — assignment submission

## Run it
Open [index.html](index.html) in any modern browser. The page is self-contained and works offline.

## Inputs
- Complete code: `DDMMYY[+/-/Y/A]NNNC`, e.g. `131052-308T`.
- Generator date: exactly `DD/MM/YYYY`.
- Select female/even or male/odd.
- Select a century marker or leave “Choose from year”.
- Individual number: whole number from 002 to 899. The app adjusts its parity to match the selected sex.

## Implemented
- Strict calendar-date parsing, including leap-year validation.
- Finnish identity code structure, date, marker, individual-number range, parity and control-character validation.
- Check character calculation from the DVV remainder table.
- Age calculation for a valid code.
- Check-character generation for a supplied date and serial.
- The assignment examples and an invalid check-character example.

## Assignment examples
- `131052-308T` → valid, Female (even).
- `331052-308T` → invalid day.
- `310252-308T` → invalid calendar date.
- Date `13/10/1952`, serial `308` → check character `T`.

## Screen recording script (about 45 seconds)
1. Open `index.html` in a browser and show the full page.
2. Click `131052-308T`; point out that it validates and reports sex and age.
3. Click `331052-308T`, then `310252-308T`; show the invalid-date messages.
4. In the generator enter `13/10/1952`, select Female/even, leave serial `308`, then click Generate. Show the result `131052-308T`.
5. Briefly show the input instructions and DVV source at the bottom.

On Windows, use Snipping Tool’s screen recording button or Xbox Game Bar (Win+Alt+R), then save the recording as MP4. I could not create an actual screen recording from this environment, so this script and the steps are provided instead.

## Reference
DVV: https://dvv.fi/en/personal-identity-code


