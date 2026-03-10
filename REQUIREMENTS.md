# Coffee Personality Quiz — Requirements

## Personality → Coffee Pairings

| Personality | Coffee | Tagline |
|---|---|---|
| Bold Adventurer | Double Espresso | "You live for intensity" |
| Social Butterfly | Cappuccino | "Coffee is better with company" |
| Night Owl | Red Eye (coffee + espresso shot) | "Sleep is optional" |
| Practical Pragmatist | Large Drip, Whatever's Fresh | "Just make it work" |

## Result Display

**Single recommendation** — show the top personality only.
Example: "You're a Night Owl! Your coffee: Red Eye."

## Visual Style

**Mix of Style 1 + Style 2:**
- Layout: Clean and minimal (lots of whitespace, card-based, simple typography) — like Style 2
- Colors: Bright and energetic (vibrant accent colors, fun feel) — like Style 1
- Rounded corners, friendly feel, progress indicator at top

## Images

One photo per personality result (stored in `public/`):
- `espresso.jpg` — Bold Adventurer
- `cappuccino.jpg` — Social Butterfly
- `red-eye.jpg` — Night Owl
- `drip-coffee.jpg` — Practical Pragmatist

## Icons

Yes — include emoji icons next to each answer option.

## Quiz Questions

**Question style:** Lifestyle & preferences

---

**Q1: Your ideal Saturday morning looks like...**
- 🏔️ Up at 6am, hiking before most people are awake → Bold Adventurer
- ☕ Slow start, coffee in hand, nowhere to be → Practical Pragmatist
- 📱 Group chat already blowing up with weekend plans → Social Butterfly
- 🌙 What morning? You were up until 3am → Night Owl

**Q2: Your approach to a big work project is...**
- 🔥 Dive in headfirst, figure it out as you go → Bold Adventurer
- 📋 Make a list, get it done, move on → Practical Pragmatist
- 🤝 Rally the team — it's better together → Social Butterfly
- 🌛 Best work happens after 10pm anyway → Night Owl

**Q3: Your food order at a new restaurant...**
- 🌶️ Whatever sounds the most intense or unusual → Bold Adventurer
- 🍔 Whatever looks good and filling — no overthinking → Practical Pragmatist
- 👀 You ask the table what they're getting first → Social Butterfly
- 🍕 Late-night delivery counts as dining out, right? → Night Owl

**Q4: Your travel style is...**
- 🎒 Backpack, one-way ticket, no plan → Bold Adventurer
- 🗺️ Booked, budgeted, and ready to go → Practical Pragmatist
- 👯 Group trip or bust — solo travel sounds lonely → Social Butterfly
- 😴 You sleep on the plane, arrive, figure it out → Night Owl

**Q5: Your relationship with your phone is...**
- 📵 Off when you're in the wild — disconnecting is the point → Bold Adventurer
- 🔔 Notifications on, but only for things that actually matter → Practical Pragmatist
- 💬 Always on — you have 6 active group chats → Social Butterfly
- 🌑 Do Not Disturb all day, unsilenced at midnight → Night Owl

## Scoring Logic

Each answer maps to one personality. After 5 questions, tally which personality was selected most. Display that personality and its coffee recommendation.
