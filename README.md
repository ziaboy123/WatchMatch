# WatchMatch

Watch recommendations that fit the wrist, style and budget of the person asking. Take a short quiz,
swipe through a few watches to say what you like, and get matched from a curated set of 100+.

**Live at [daniyalzia.co.uk/watchmatch](https://daniyalzia.co.uk/watchmatch)**, no sign-up needed.

![WatchMatch's landing page](docs/screenshots/home.jpg)

## How it works

- **Quiz** (`app/quiz`): wrist size, style, lifestyle and budget narrow the field and score each watch
  (`lib/recommendationEngine.ts`).
- **Swipe** (`app/swipe`): likes, maybes and dislikes become weighted preferences for brand, category,
  style, movement, case size and price (`lib/preferenceEngine.ts`).
- **Results** (`app/results`): the best matches from both.
- The watches are plain data in `data/watches.ts`, and photo credits are on the site's credits page.

## Stack

Next.js 15, React 19, TypeScript, Tailwind CSS and Framer Motion.

## Running locally

```bash
npm install
npm run dev
```

Then open <http://localhost:3000/watchmatch>.

## Licence

The code is [ISC](LICENSE). Watch photos and brand names belong to their owners.
