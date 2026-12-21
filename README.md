# Pioneer
A Claude plugin that creates a spaced repetition study plan, schedules it on your Google Calendar, and keeps adjusting it as life happens.

> In active development. Click **Watch -> Custom -> Releases** on this repo to get notified of updates.

## Quick start
**1. [Download the plugin](https://github.com/gyacu2000/pioneer/raw/main/pioneer-v0.1-beta.plugin)**

**2. In Claude, navigate on the left sidebar to Plugins -> Add -> Upload Pluign**

**3. Start a new chat and type: "Set up Pioneer"**

**4. Follow the prompts to connect Google Calendar and Google Sheets**

**5. Start studying**

## How it works
### 1. Build your review list
Tell Pioneer what you need to study. Paste missed question topics:
  
> "Add these topics to my study sheet: renal tubular acidosis, beta blockers, brachial plexus injuries"

Pioneer adds them to your study sheet, groups related topics, and maps each one to the USMLE Step 1 Blueprint so you can see which systems you're covering and which you're missing. 

### 2. Tell it when you can study

> "I can study 6-9pm on weekdays and 9am-1pm on Saturday"

### 3. Get a plan

> "Plan my week"

Pioneer creates focused review blocks and puts them on a dedicated study calendar. Each block has a clear agenda: what to review and for how long. It also brings back topics you've already studied at spaced intervals, so older material doesn't fade.

### 4. Study and check in
When a session is done, tell Pioneer how it went:

> "Rate today: renal tubular acidosis easy, beta blockers medium, didn't get to brachial plexus"

Harder rated topics come back sooner.

### 5. Adjust anytime
Plans change. Just say so:

> Something came up tonight, move my session.
> I have an extra hour. What should I review?

Pioneer reschedules and updates your calendar. It also notices topics that keep running  out of time or get pushed back, and brings them to your attention before they slip through the cracks.

### 6. Quiz yourself

> "Quiz me on my notes: [paste notes here]"

Pioneer will turn your notes into USMLE-style questions and tracks your strong and weak areas.

### 7. Daily and weekly check-ins
Ask Pioneer to send your agenda every morning and a progress report at the start of every week:

> "Send me my study plan every morning at 8am"
> "Every Sunday at 8pm, set up my week and send me a progress report"

## Acknowledgment
Comments, suggestions, and feedback are welcome. If you're a physician, medical student, or educator interested in advancing medical education through data science and artificial intelligence, I'd love to connect. 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gyacu2000/)

## License
Pioneer is free to download, use, and modify. If you use or adapt it in your work, research, or teaching, please cite it. It requires a Claude subscription, a Google account, and access to your Google Calendar and Google Drive. It is provided "as is," without any guarantees or warranties. Use it at your own risk. The author is not responsible for any data loss or damages resulting from use. This is a personal project. It is not a product of, or endorsed by, the author's school, institution, or employer. It is not affiliated with, or endorsed by, the USMLE, NBME, or FSMB.
