# UniDorms.ph
**Dorms near your campus, booked online.** A two-sided student-housing marketplace for the Philippines that connects university students with ID-verified landlords.

🌐 [unidorms.ph](https://unidorms.ph) · **Status:** Parked while it waits on business registration

![UniDorms preview](https://brentbuilds.pages.dev/img/unidorms.svg)

> 🔒 **Source code is private.** This repo is a showcase of the product, its features and its architecture.

![UniDorms home page](img/screenshots/unidorms-home.webp)

## Who it's for
- **Students** looking for dorms near DLSU, Ateneo, UP, UST and 12+ other campuses.
- **Landlords** who want to list for free with 0% commission.

## Key features
- **Listings and search** for dorms near campus
- **Landlord ID verification** and host reputation
- **Admin dashboard** for verification and listings
- **Email notifications**
- Refundable platform fee for students and a 24-hour move-in guarantee
- Rate limits and automated tests covering logins and listings

![UniDorms browse page](img/screenshots/unidorms-browse.webp)

![UniDorms listing page](img/screenshots/unidorms-listing.webp)

## Architecture (high level)
```mermaid
flowchart LR
  S[Student] --> W[Next.js web app on Vercel]
  L[Landlord] --> W
  A[Admin] --> D[Admin dashboard]
  W --> SB[(Supabase: Postgres, Auth, Storage)]
  D --> SB
  SB --> E[Email notifications]
```

## Stack
Next.js · React · Tailwind · Supabase (Postgres, Auth, Storage) · Vercel · Built with Claude Code

## Build notes
Built solo in about four months. I handled scope, specs, edge cases (like two students booking the same room) and testing, and Claude wrote the code.

## Contact
[brentbuilds.dev@gmail.com](mailto:brentbuilds.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/patrick-brent-santiago)
