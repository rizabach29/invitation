# 💌 Wedding Invitation

My own online wedding invitation, built to share with friends.

## Features

- **Personal invitations:** a link with a guest ID greets each guest by name
- **RSVP:** guests confirm attendance and how many are coming
- **Wishes:** guests leave a message for the couple
- **QR check-in:** scan a guest's QR code at the venue to mark them present
- **Guest list:** a signed-in admin page to manage guests
- **The details:** animated scrolling, countdown, dress code and background music

## Tech stack

Next.js · TypeScript · Supabase · Tailwind CSS · Radix UI · Framer Motion · Lenis

## Run it locally

Create `.env.local` with your Supabase project:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

The app uses two tables, `guests` and `wishes`. Their columns are typed in [`app/type.ts`](app/type.ts).

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Add `?id=<guest-id>` to see a personal invitation.
