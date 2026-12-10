# Kasavu

A booking platform concept for salons, spas and wellness providers, launching first in Kannur, Kerala.

This repository holds a static website and a working prototype app. Both are plain HTML files with no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Landing page with a booking demo, a Google Form waitlist button and a WhatsApp message form |
| `app.html` | Prototype app with customer login, salon login, a salon dashboard and an admin panel |
| `README.md` | This file |

The two pages link to each other using relative links, so keep these exact file names and keep both files in the same folder.

## Deploy on GitHub Pages

1. Create an account at [github.com](https://github.com) if you do not have one.
2. Click **New repository** and name it, for example `kasavu`. Set it to **Public**, because free GitHub Pages hosting needs a public repository.
3. Click **Add file**, then **Upload files**. Drop in `index.html`, `app.html` and `README.md`, then click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
5. Wait a minute or two and refresh the Pages screen. A green box shows your live link.

Your GitHub username is `svvsgit`, so your site will be at one of these addresses:

- `https://svvsgit.github.io/kasavu/` if the repository is named `kasavu`. The app is at `https://svvsgit.github.io/kasavu/app.html`.
- `https://svvsgit.github.io/` if the repository is named exactly `svvsgit.github.io`. The app is then at `https://svvsgit.github.io/app.html`.

## Check it works

Open the live link on your phone, because most visitors in Kannur will be on mobile.

1. Tap through the booking demo on the landing page.
2. Tap **Join the waitlist** and confirm your Google Form opens.
3. Fill in the WhatsApp form, tap **Send on WhatsApp**, and confirm the message arrives with the right text.
4. Tap **Log in** and confirm it opens the app.
5. In the app, log in as a customer and book a slot. Then log in as a salon and confirm the booking appears.

## Demo logins

The logins in the app are simulated.

| Role | How to log in |
| --- | --- |
| Customer | Any name, any 10 digit mobile number, OTP `1234` |
| Salon | Pick a salon, any 10 digit mobile number, OTP `1234` |
| Admin | Password `admin` |

## Update the site later

1. Open the file in your repository, for example `index.html`.
2. Click the pencil icon, paste in the new version, and click **Commit changes**.
3. The live site refreshes in about a minute.

## Use your own domain

1. Buy a domain from a registrar such as GoDaddy, BigRock or Namecheap. Prices change, so check at checkout.
2. In the repository, go to **Settings**, then **Pages**. Type the domain into **Custom domain** and save.
3. At your registrar, add the DNS records that GitHub shows you. GitHub's help page "Configuring a custom domain for your GitHub Pages site" lists the exact values.
4. When GitHub verifies the domain, tick **Enforce HTTPS**.

## Settings you may want to change

- **WhatsApp number:** in `index.html`, search for `919400092629` and replace it, using the country code with no plus sign or spaces.
- **Google Form link:** in `index.html`, search for `docs.google.com/forms` and replace the link.
- **Name and launch city:** the placeholder name is Kasavu and the launch city is Kannur. Search for these words in both files to change them.

## Limits of this prototype

- The logins and the OTP are simulated. Anyone can open the admin page.
- App data is stored only in the browser that made it. A booking made on one phone does not appear on a salon owner's phone.
- Salon and admin figures start from made-up sample data for three Kannur salons.
- The landing page booking demo does not save anything.

Do not use the app with real salons and customers yet.

## Next steps for a real launch

- Add a backend such as Supabase or Firebase for a shared database.
- Add real phone OTP login, for example through MSG91.
- Add UPI deposits to reduce no-shows.
- Add WhatsApp booking confirmations and reminders.
- Add reviews, staff calendars and a Malayalam version.
