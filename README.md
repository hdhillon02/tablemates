# Tablemates

**A 3D planning tool for brand dinners.** [Try it here](https://hdhillon02.github.io/tablemates/), or [open it on Claude](https://claude.ai/artifact/Hi3br92NAo6w3ZCzjV22W5).

![Tablemates: doodle guests around a long dinner table in a white and baby blue room](screenshot.jpg)

When a brand hosts a small dinner, who sits next to who matters. You don't want competitors side by side, and you want every guest near someone from your team. That's hard to picture in a spreadsheet, so I built a table you can see, spin and rearrange.

## What you can do
- **Import your guest list** from Excel or a CSV, or paste it in. Extra notes, like how warm a lead is, show up on each person's card.
- **Track RSVPs.** Check someone off and they sit down at the table.
- **Pick your seating rules**, like "no competitors side by side" or "every guest sits next to someone from your team." The table rearranges itself to follow them.
- **Type your own rule**, like "Keep Chillbucket away from Staycove."
- **Drag people to new seats.** It warns you if a move breaks a rule.

## Make it your own
Everything in here is a sample, so swap in what fits your dinner.

**Right in the tool, no code**
- **Guest list:** open Guest list, click "Import your list," and add your own guests. Your list clears when you refresh, so keep your spreadsheet handy.
- **RSVPs:** check people on or off as they reply.
- **Seating rules:** turn rules on or off, or type your own.
- **Seats:** turn on Manual arrangement and drag people around.

**In your own copy**

Fork this project or download `index.html`, then open the file and search for these words:

| What to change | Search for |
|---|---|
| Dinner menu | `const MENU` |
| Agenda and times | `const AGENDA` |
| Your team and customers | `const H5` |
| The sample guests | `const B=` |
| Wall and chair colors | `burg=M(` and `velvet=` |

If you don't code, give the file to Claude and tell it what to change, like "Swap in this menu and make the room sage green." That's how I built it too.

## How I built it
I designed it and directed the build with Claude: what it should do, how the room should feel, and the hand-drawn doodle guests. It's one HTML file using [three.js](https://threejs.org), with no login and no database. Your guest list stays in your browser and is gone when you refresh.

## Good to know
- This is a concept. The companies, people and menu are all made up.
- It seats 15: 10 guests, 3 people from your team and 2 customers.
- Typed rules cover who sits together, who stays apart and who gets the end of the table. Anything else is saved as a note.

## What I'd add next
- Saving and sharing a table with your team
- Different table shapes and sizes
- Live RSVPs from an event page or CRM

Built by [Harneet Dhillon](https://hdhillon02.github.io).
