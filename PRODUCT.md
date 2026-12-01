# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
A mix, served equally (confirmed by the owner):
- Casual bettors on a phone checking scores, odds and a pick or two, often during or right before games.
- Fantasy players setting lineups (NFL, college football, NBA, NHL, FPL, F1) and looking up player stats, often on a laptop before deadlines.
- Data-minded bettors who compare our simulations with DraftKings and Kalshi, read the "why" breakdowns and check the track record before betting.

## Product Purpose
Monte Sports Lab (montesportslab.com) simulates games, races and fantasy weeks up to 1,000,000 times and shows where the numbers point: live scores with DraftKings and Kalshi odds, best bets where our simulation rates a team above the Kalshi price, fantasy lineup optimizers, player stats, parlays, March Madness brackets and a public track record. Success: people understand a number at a glance, trust it because the reasoning and record are visible, and come back.

## Positioning
Every number is our own Monte Carlo simulation, set beside the market (DraftKings and Kalshi) with a plain-English reason and a public, honestly graded track record, losses included. Free, no sign-up, nothing for sale.

## Operating Context
- Streamlit app (main.py, views/, ffmc/) started through app.py, which wraps it in st.App with server-rendered SEO pages (seo/). Hosted on Render Starter (512 MB memory, ~0.5 CPU); memory limits are real constraints.
- Data: ESPN public APIs (scores, odds, injuries, stats, news), Kalshi public markets, ESPN Fantasy, FPL, F1 Fantasy.
- Pages: Home, Live Odds (+ game pages), Best Bets, Player Stats, NFL/college football, NBA and NHL fantasy, March Madness, FPL, F1 Fantasy, Parlay Lab, Niche, Track Record, How it works, guides.
- Light and dark mode (follows the device, with a toggle). Must work on phones (header switches to a Menu button under 1080px).

## Capabilities and Constraints
- Streamlit controls the page shell: styling is applied through injected CSS and HTML blocks (ffmc/ui.py SITE_CSS, per-page CSS), and widgets are Streamlit's own.
- Model facts that copy must stay true to: team ratings from results with strength of schedule, injuries and back-to-backs (NBA, WNBA, NFL, NHL), tuned by backtest; in testing, DraftKings and Kalshi were more accurate than our model in most sports, so "we like X more than the market" is an opinion, not a guaranteed edge.
- Logo: bell-curve bar mark (static/brand/mark.svg) and "Monte Sports Lab" wordmark; share image static/brand/og.png.

## Brand Commitments
- Name: Monte Sports Lab (logo wordmark "Monte Sports Lab").
- Voice: plain English, human, honest about uncertainty and losses; explain what numbers mean in money ("bet $10, get back $X"). Not "AI-looking", not hype.
- Responsible-gambling note on betting pages (21+, 1-800-GAMBLER).

## Evidence on Hand
- Real data on every page (live scores, odds, simulations, track record replays). No testimonials, user counts or press exist; none may be invented.

## Product Principles
1. A number is only useful with its meaning: show what it means in money and why the model thinks it.
2. Honesty over hype: show losses and the market's view next to ours.
3. Glanceable first, deep on demand: the headline answer at a glance, the reasoning one tap away.
4. Every sport, one consistent language: the same patterns for odds, picks and lineups across pages.
5. Fast and light: everything must run inside a small server.
