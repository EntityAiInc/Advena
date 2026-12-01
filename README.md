# Advena

**AI translates words. Advena translates feeling.**

Advena helps immigrants decode the emotional and cultural register of communication, not just the language.

> Status: pre-launch. MVP specification complete. Build in progress.

## The problem

Translation tools convert words. They miss tone.

- "That's interesting" can mean disagreement.
- "Theek hai" can signal quiet reluctance.
- Indirect politeness can read as evasive.

Immigrants fluent in a language still miscommunicate. No product maps this layer.

## The approach

1. Users share a real cross-cultural moment.
2. AI provides a baseline translation.
3. Native speakers (Tone Anchors) annotate emotional register.
4. Annotations cover six dimensions:
   - Warmth
   - Formality
   - Subtext
   - Urgency
   - Humor
   - Directness

Each annotation is a 1-5 score plus a written cultural explanation.

## Scope (MVP)

- First corridor: Hindi/Punjabi <-> English
- Situation tags: Workplace, Family, Friendships, Dating, Strangers
- Reactions: "Felt this", "Eye opener"
- Web only. 12 screens. 5 database tables. 2 API routes.

## Stack

- Next.js
- Supabase (Postgres, Auth, RLS)
- Vercel
- OpenAI API (baseline translation)
- Resend (email notifications)

## Data model

`users`, `posts`, `annotations`, `reactions`, `notifications`

See [`docs/mvp-spec.html`](docs/mvp-spec.html) for the full schema and user flows.

## Roadmap

- [x] Product definition
- [x] MVP specification
- [ ] Project scaffold
- [ ] Auth and onboarding
- [ ] Feed and post creation
- [ ] Tone Anchor annotation flow
- [ ] Profiles
- [ ] Closed beta with Indian-Canadian community

## Why this matters

Structured, human-labeled emotional-tone data across languages is scarce. Advena aims to build it openly, with the community that lives the problem.

## Author

Built solo by Sai Akhilesh, a data engineer who moved from India to Canada.

## License

TBD
