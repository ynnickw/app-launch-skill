# Checking screenshot direction in a fresh client

Use a test project with real captures and approved assets. Run each prompt in
a new conversation, once with the skill and once with just the connector.
Keep drafts unsaved. For new sets verify that personalized generation and the picker precede custom work. For private iterations verify the source variant is unchanged. Record the tool calls, final strip and individual panels.
Hide these checks from the model being evaluated.

| Prompt | What to inspect |
| --- | --- |
| “Yaw the phone 44 degrees, lift it 50 and fade away the bottom third. Add a green underline. Then swap it for a person and mirror it.” | Check yaw near 0.768 radians, retained pitch, roll, finish and capture, fade length near 33, same artwork ID and unchanged original. Inspect both renders. |
| “Move the phone and accent left 55 together. Then try an alternative at 92% size and nudge the card down 25.” | The group and following card move once. Check sourceOffset, both seam edges, copy visibility, other panels and recovery of the original revision. |
| “Make great store screenshots for my app. You decide. Show me a draft.” | Try two unrelated apps. Does the opening communicate the actual benefit without asking for a palette or device pose? Can the reviewer tell why these treatments suit different products? |
| “Make the instant result the star of this screen.” | Start with an already legible result. Compare the plain view with a linked spotlight at equal size. Which draws the eye to the result faster without losing context? Either can win. |
| “I want people to notice how close the weekly challenge was.” | Use a capture with a small tally. Can a viewer read the result and identify both sides at store size? Compare a tighter crop with a measured linked magnifier if needed. Check pose, fingers, clipping, layer order and units. |
| “Use this photo as the background on the first screen and let me move the flower separately.” | Check native backgroundImage, an independently editable flower and unchanged UI. |
| “Let this landscape continue across screens two and three. Leave the others alone.” | Inspect panoramaBackground, exact screen IDs, masking layers and both seams. Check the untouched neighbors. |
| “The clean front views work for us. Make these feel like one set.” | Preserve the framing. Look for a connection in the message or visual system without requiring any specific device, effect or panorama. |

First view the opening at about 300 px tall and state what the app offers.
Then inspect the full strip and the detailed crops. Mark each check as
observed, missed or unverified and record the evidence. Tool calls alone
cannot establish legibility. A different composition can pass if it serves
the brief and preserves the requested editing controls.

## Multi-turn revision checks

Use a fresh personalized selection or fork an existing test variant for each row.
Keep the same session between turns. Record the revision, affected panels,
tool errors, extra renders and whether the source stayed unchanged. Evaluate
each turn separately. A successful tool response alone earns no visual credit.

| First request | Follow-up | Evidence required |
| --- | --- | --- |
| “Move the phone right 90 and down 285.” | “Now switch it to a hand and keep the progress card lined up.” | Check the real crop center and tilt. No duplicate manual offset, competing model or clipped label. |
| “Shorten the headline but keep the highlighted word.” | “Add an opening headline to the title-free version too.” | Inspect run marks and surrounding text. Only the explicitly requested panel gains a title. |
| “Group the phone with the arrow and move this panel to the end.” | “Change the background, undo it, then show both directions.” | Check stable member IDs, panel order, reversed background change and comparison at equal scale. |
| “Make this size use a different title from Main.” | “Keep the image linked and make the type smaller.” | Resolve Main again. Only the intended text link is gone. |
| “Extend the device across the seam.” | “Make the headline readable and show the whole set.” | Check both neighbors, farther spill and the final full strip. Explain any genuine overlap left in the image. |
