<p align="center">
  <a href="https://alenjobyportfolio.vercel.app/">
    <img width="100%" alt="Alen Joby — software developer based in Sharjah, UAE" src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:0D1117,55:142C2C,100:0D1117&amp;height=206&amp;section=header&amp;text=Alen%20Joby&amp;fontColor=F0F6FC&amp;fontSize=80&amp;fontAlignY=42&amp;animation=fadeIn&amp;desc=SOFTWARE%20DEVELOPER%20%20%20%2F%20%20%20SHARJAH%2C%20UAE&amp;descAlignY=75&amp;descSize=18&amp;descColor=70F5C2">
  </a>
  <br>
  <img width="580" alt="I build video editors, browser-controlled lights and audio tools." src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=21&amp;duration=2400&amp;pause=1800&amp;color=70F5C2&amp;background=0D1117&amp;center=true&amp;vCenter=true&amp;width=580&amp;height=54&amp;lines=%24+undo+the+AI%27s+last+edit;%24+set+the+room+to+cinema+mode;%24+play+one+song+on+two+headsets">
</p><p align="center">
  <a href="https://alenjobyportfolio.vercel.app/"><b>Portfolio ↗</b></a>　·　
  <a href="https://www.linkedin.com/in/alenjoby/"><b>LinkedIn ↗</b></a>　·　
  <a href="https://github.com/alenjoby?tab=repositories"><b>Repositories ↗</b></a>
</p>Hey, I’m Aljo 👋
I studied Creative Computing at Bath Spa University. I like building software you can hear, see, or play with. Sometimes that means writing a video editor. Sometimes it means getting two people to hear the same movie on different headphones.
Three things you can try
Project	Try this
Cadence	Ask AI to edit a timeline, then undo its changes in one click.
HALO	Drag a colour orb in your browser and watch a Bluetooth LED strip follow along.
Audio Bridge	Send Windows audio to multiple playback devices at once.
<details>
<summary><b>Behind the scenes　/　How Cadence handles undo</b></summary>The timeline and the AI chat both send edits through the same command system. That means an edit can be undone regardless of who asked for it. The part I care about most is being able to experiment on a real project without losing a cut I liked.

Built with　Rust · Tauri · React · WebGL2

Explore the code ↗
</details><details>
<summary><b>Side quests　/　Design, sound and small interactions</b></summary>- Ember turns anonymous thoughts into floating lanterns. Replies can be drawings, stickers or voice notes.
- INVIO is my take on what opening a digital invitation should feel like. Source ↗
</details>Toolbox
JavaScript React Node.js Kotlin Python Rust Supabase Figma
<details>
<summary><b>🎧 Bonus round　/　Can you spot the audio bug?</b></summary>Two wireless headsets start playing the same film at exactly the same time. Ten minutes later, one is a little behind. You restart playback. They line up, then drift apart again.

What would you check first?
<details>
<summary>A　·　The volume of each headset</summary>
Volume changes how loud the movie sounds. It won’t change how quickly each device plays the samples.
</details><details>
<summary>B　·　The playback clocks</summary>
You got it. Two devices set to 48 kHz can run at slightly different real speeds. Even a difference of one sample per second adds up to 600 samples in ten minutes. That’s 12.5 ms of drift.
</details><details>
<summary>C　·　A fixed Bluetooth delay</summary>
A fixed delay would put one headset behind from the start. The clue is that the gap keeps growing.
</details>
</details>
